# Binate TODO

Tracks open work items, grouped by the subsystem / root cause they touch.
Completed items live in [claude-todo-done.md](claude-todo-done.md).

## CRITICAL

### LLVM's IndVarSimplify miscompiles a loop whose `&&` exit test follows a bounds check: -O2 builds can run it past its end — 🔴 NEEDS DECISION (found 2026-12-01, work-1, building a not-yet-landed checker change)

A checker loop `for j := 0; j < i && !dup; j++ { dup = types.CharEq(te.Fields[j].Name, name) }` (a duplicate
field check in a change not yet landed) is compiled by LLVM at -O2 into a loop that tests `j < i` only on its
first pass: for i >= 2 it runs on until `CharEq` is true, which happens at j == i (a field against itself).  So
a gen1 built with it (`--cflag -O2`, scripts/build-bnc.sh) reported every struct field from the third on as a
duplicate and stage 2 failed; a bnc built from the same tree without -O2 is correct, and so is one built with -O2
by an older compiler from main (the loop is new).

Root cause: LLVM, not our IR.  After loop-rotate, IndVarSimplify replaces the exit test `j+1 >= i` inside
`select(j+1 >= i, true, c)` with its first-iteration value (`i == 1`, named `.first_iter`) when an earlier exit
of the loop has an exit count SCEV cannot compute (here the bounds check against a length reloaded each
iteration).  Homebrew LLVM 22.1.5 (`opt`) and Apple clang 21 both do it; no `-mllvm` indvars option turns it
off.  The IR below has no undefined behavior: built unoptimized with a C driver (f returns false, fail and
report print, *lenp = 5) it prints only `done`; after `opt -passes='loop-simplify,lcssa,loop(loop-rotate)'` then
`'loop-simplify,lcssa,loop(indvars)'` (or clang -O2) it calls fail three times.  Without the bounds-check exit
the rewrite does not happen; it does not matter whether the failure path is `unreachable`.  Plain C with the
same loop is not hit (clang emits it differently).

Exposure: our LLVM backend emits a loop's `&&` condition as branches LLVM folds into this select, and a slice
index as a bounds check against a reloaded length, so a Binate loop `for ...; a < b && x; ...` whose body
indexes a slice is the shape -- in every LLVM -O2 build: gen1, the release bnc, and users' -O2 programs.  The
native backends are not affected.
A scan of cmd/bnc's cone (74 packages and cmd/bnc, each one's IR from a current bnc put through clang -O2 and
searched for `.first_iter`) found two rewrites: the new checker loop, and asm/parse's armContains, whose test
(`i + len(sub) < 0`) has the same value on every pass, so that one is sound.  Code outside the cone (bni, bnlint,
the VM, the stdlib, user programs) has not been scanned.

Repro (`varC.ll`):

```
declare i1 @f(i64, i64)
declare void @fail(i64, i64)
declare void @report(i64)

define void @t(ptr %lenp) {
entry:
  %len0 = load i64, ptr %lenp, align 8
  %any = icmp sgt i64 %len0, 0
  br i1 %any, label %obody, label %oexit
obody:
  %i = phi i64 [ 0, %entry ], [ %in, %opost ]
  %iz = icmp eq i64 %i, 0
  br i1 %iz, label %opost, label %ibody
ibody:
  %j = phi i64 [ 0, %obody ], [ %jn, %ok ]
  %len = load i64, ptr %lenp, align 8
  %inb = icmp slt i64 %j, %len
  br i1 %inb, label %ok, label %bad
bad:
  call void @fail(i64 %j, i64 %len)
  br label %opost
ok:
  %c = call i1 @f(i64 %i, i64 %j)
  %jn = add nuw nsw i64 %j, 1
  %done = icmp sge i64 %jn, %i
  %ex = select i1 %done, i1 true, i1 %c
  br i1 %ex, label %iexit, label %ibody
iexit:
  br i1 %c, label %rep, label %opost
rep:
  call void @report(i64 %i)
  br label %opost
opost:
  %in = add nuw i64 %i, 1
  %olen = load i64, ptr %lenp, align 8
  %more = icmp slt i64 %in, %olen
  br i1 %more, label %obody, label %oexit
oexit:
  ret void
}
```

Decided 2026-12-01 (user: "Rewrite the loop"): the checker loop is written without the `&& !dup` condition (a
helper that returns on a match), and its change goes ahead; under clang -O2 the check package then has no
`.first_iter` rewrite at all.  Still open:
1. Report it upstream (an LLVM issue with this repro), and
2. what to do here meanwhile: (a) have our LLVM backend avoid the shape -- e.g. emit the bounds check's length
   so SCEV can count that exit, or the `&&` differently -- which can only make it rarer, not rule it out; (b)
   build gen1 / the release bnc at a lower clang level, or with IndVarSimplify left out (`-mllvm` has no switch
   for it, so this means a custom pipeline); (c) leave the builds alone and rewrite each loop found to hit it,
   as was done for the checker's.

## MAJOR

### `bnc -g` succeeds when clang rejects its debug info: clang drops the module's debug info with a warning, and no test sees it — 🔴 OPEN MAJOR (found 2026-12-07, work-7, review of the batch's inlined-location change; pre-existing)

When the LLVM backend's `.ll` holds debug info the IR verifier rejects, clang prints the verifier's text and
"warning: ignoring invalid debug info", strips the module's debug info, and exits 0, so bnc exits 0 and the program
has none (`breakpoint set -f main.bn -l 12`: "no locations").  The review showed it end to end with a `clang` first in
PATH that deleted every `inlinedAt` ("!dbg attachment points at wrong subprogram for function").  The conformance
runners keep a compile's output only when no binary comes out (conformance/runners/builder-comp.sh), so a
`BINATE_FLAGS="-g -O1"` conformance run passes with every module's debug info rejected: a wrong DILocation or
DILocalVariable from codegen goes unseen by every test but an lldb e2e.  Fix to be worked out: make the rejection
fail the compile (bnc reading clang's diagnostics, or a clang option that makes that warning an error -- check
which clang versions CI has), with an e2e that feeds bnc's `-g` path invalid debug info and expects the failure.

### bnas folds a same-section difference with an indirect function (`f - .`) to the resolver's offset, as clang does; GNU as relocates `f - .` and rejects the others — 🔴 NEEDS DECISION (found 2026-12-07, work-6, review of the batch's indirect-function change; pre-existing)

With `.type f, %gnu_indirect_function`, `f: nop`, `g: nop` and `.uint32 f - .` in f's section, bnas and clang write the
distance to f -- the resolver -- with no relocation; GNU as 2.42 (AArch64, arm32) writes R_AARCH64_PREL32 /
R_ARM_REL32 against f, which the linker resolves to the function the resolver returns, as it does `adr x0, f` (a
relocation since the batch's change).  `.uint32 g - f` in f's section and `.uint64 f - g` in another one GNU as rejects
("can't resolve .text - f", "can't resolve f - g"); bnas and clang fold them.  The fold is made while parsing
(differenceOf, asm/parse/expr_diff.bn), and a `.type` may follow the uses, so GNU as's rule needs the first pass's
recorded types in the second.  Options: (a) GNU as's rule -- `f - .` a PC-relative relocation against f, any other
difference naming an indirect function an error -- recommended: every reference to an indirect function then
reaches the function, as branches, addresses and references through aliases do (bnas follows GNU as over clang for
those already); (b) clang's fold, documented as an offset to the resolver.  Test: assemble_ifunc_test.bn's
TestAssembleFileElfIndirectFunctionLikeClang, whose TODO names this entry.

### bnas resolves a branch to a local indirect function (STT_GNU_IFUNC) in place, or relocates a reference to one against its section: the linked program runs the resolver as the function — 🟡 IN PROGRESS (claimed 2026-12-07, work-6, self-drive batch); was 🔴 OPEN (MAJOR: wrong code after linking; found 2026-12-07, work-6, a review's probes of the alias-redefinition change; pre-existing)

With `.type f, %gnu_indirect_function` and `f:` in the same section, clang keeps every reference to f a relocation
against f, which the linker sends through an IPLT entry (a call or branch) or an IRELATIVE (an address), reaching the
function the resolver returns; so does GNU as 2.42 on AArch64 and arm32 (x86-64 GNU as not probed).  bnas, with and
without the batch's alias changes:
- x86-64 ELF: `call f`, `jmp f` and `lea rax, [rip + f]` are resolved in place (clang: R_X86_64_PLT32, PLT32 and
  PC32 against f), and `.uint64 f` is R_X86_64_64 against `.text`; a GOTPCREL reference keeps f.
- AArch64 ELF: `bl f` and `b f` are resolved in place (clang: CALL26, JUMP26 against f); `adrp` / `add :lo12:` and
  `.uint64 f` are against `.text`.
- arm32 ELF: `bl f` keeps R_ARM_CALL against f; `b f` is resolved in place (clang: R_ARM_JUMP24) and `.uint32 f`
  is R_ARM_ABS32 against `.text`.
Through an alias of f the same (the review's probes).  Each such use calls the resolver, or takes its address, in
place of the function's.  The x86-64 `@PLT` NEEDS DECISION entry (bnas section) is about ordinary local symbols;
an indirect function's references are wrong code either way.  Fix: a reference to an indirect function keeps a
relocation against the symbol, on every arch -- never resolved in place nor made section-relative -- with a test
of each form above against clang's relocations.

### Compiled code calling a bytecode function value passes a narrow integer argument with the caller's high bits, and the VM compares them — 🟡 IN PROGRESS (claimed 2026-12-07, work-6, self-drive batch); was 🔴 OPEN (major: silent wrong results; found 2026-12-07, work-3, probing narrow arguments while lifting the seven-word limit; pre-existing)

ABI doc 03 §3.3 says a narrow scalar rides its dispatch slot with only its low bits guaranteed, and a consumer
shall not rely on the high bits.  The VM's fixed trampolines do: closureArgv (pkg/binate/vm/vm_trampoline.bn)
copies a0 .. a6 verbatim into the callee's argument slots, and the VM keeps a narrow integer in canonical form
(sign-extended for a signed type, zero-extended for an unsigned one; vm/lower_cast.bn), so a comparison reads the
whole word.  Probe (e2e/xmfuncvalue.sh's host, built by gen1 with its default backend, LLVM, on aarch64 macOS):
compiled code calling a bytecode `func(i8 int8, i16 int16, i32 int32, u8 uint8, u16 uint16, t bool, f32
float32) int` with -3, -300, -70000, 250, 65000, true, 1.5 -- seven words, through TrampolineScalar -- and the
callee testing `i8 == -3`, `i16 == -300`, `i32 == -70000`, `u8 == 250`, `u16 == 65000`: all five were false
(the bool, the float32 and `cast(int, i8) < 0` held, a cast re-extending from the width).  The native backends'
callers were not probed.  The sub-word RESULT direction is fixed VM-side already (the 25117a2e VM-narrow
mechanism, see "cross-mode coerced-agg func-value ABI"); this is the argument direction.

Fix: the trampolines canonicalize each narrow integer user argument from its width and signedness before
execFunc -- lowering records them per user parameter slot, as CaptureBytes / CaptureSigned do for captures
(writeCaptures reads a narrow capture with loadSubWord).  closureArgvPacked too, so a host's packed words get the
same treatment (compiled code's call_packed words are canonical already: the wide-call rewrite sign-extends a
signed narrow argument).  Test: that probe as an e2e/xmfuncvalue.sh case (expect every bit, 255), and one with
the same arguments past the seventh word (call_packed), which passes today.

### A declared `iota` read by a non-grouped constant computed through a float is replaced by 0 in IR-gen -- silent wrong value on native, a clang error on LLVM — 🟡 IN PROGRESS (claimed 2026-12-07, work-7/session ff6d76c5, self-drive batch 2); was 🔴 OPEN MAJOR (silent wrong code; found 2026-12-07, work-7, a review of the grouped `iota` false-cycle fix; pre-existing)

`const iota = 2.5` and `const G = 2.0 * iota`, then `testing.Println(G)`: the native backend prints 0.000000, where
5 is right, and on LLVM clang rejects the IR (`'%v4' defined with type 'i64' but expected 'double'`); the same
with the name `jota` prints 5.  Reproduced with a bnc of binate main `dd1eaac17`.  IR-gen stashes a constant
computed through a float to re-lower at each read (constFromInitializer -> stashConstExpr, irgen
gen_const_fold.bn), and stashConstExpr runs substituteIota, which replaces every identifier named `iota` by the
literal iota value -- 0 for a constant outside a group, whose `iota` is never the index (spec decl.const.iota; the
checker looks it up, and constval reads it as the index only in a group).  The grouped-`iota` false-cycle fix
makes more programs reach it: `const ( F = 1.5 * cast(float64, iota); iota; H )` with `const G = 2.0 * iota`
now checks, and G is 0 where 3 is right.  Fix: substitute only for a group member (constFromInitializer's
inGroup); a conformance test of both programs.  work-1's in-progress iota-hiding change names gen_const_fold.bn's
match of the name too (for a declaration inside a member's function literal), so the two meet there.

### A generic built while a grouped const spec is checked reads the spec's `iota`: a declared `iota` in the generic is silently the member's index — 🟡 IN PROGRESS (claimed 2026-12-07, work-1, with the iota-hiding entry; decided 2026-12-07: fix (b), a marker scope binding iota for each spec, in that change); was 🔴 OPEN (MAJOR: silent wrong code; found 2026-12-07, work-1, review of the iota-hiding change; pre-existing, a bnc from an earlier main alike)

`const iota = 3`, `type G[T any] struct { a [iota]T; tail T }`, `func (g *G[T]) Fill(v T) { for i := 0; i < iota; i++
{ g.a[i] = v } }` and `const ( A = sizeof(G[int8]) )`: G[int8] is built during A's check with the checker's iota still
0, so its `a` is `[0]int8`, and main's `var g G[int8]; g.Fill(1)` fails with "index out of bounds: 0 (len 0)" (with `A
= 1` it prints 3 7 1).  The same for a generic alias (`type GA[T any] = [iota]T`), a generic type's method's result
and a generic function's result read in a member (`B = len(h[int16]())`): the instance is cached, and the whole
program uses it.  The paths that build a generic's declaration or instance set c.Scope to `NewScope(<the generic's
home>)` without enterPackageDecl, so c.Iota is never cleared: check_generic_populate.bn, check_func_instance.bn
(resolveInstanceSignature), check_generic_alias.bn, check_impl_instance.bn, check_instances.bn,
check_generic_backfill.bn, check_decl_func_generic.bn, check_deferred_constraints.bn, check_instance_rejudge.bn,
check_opaque_inst.bn.  Without a declared `iota` the generic's own check reports `undefined: iota`, so the miscompile
needs one.

With the iota-hiding change (not yet landed) the result depends on the generic's file: declared in another file than
the group, the scope walk passes the package scope and finds the declaration (right, by accident); in the group's file
it meets the group's file scope first and reads the index.

Fix options: (a) clear the iota state at each such entry, through one helper as enterPackageDecl does; (b) bind iota
with a scope of its own -- push a marker scope around each spec's expression, and take the index only where the scope
walk meets it, which a generic's scope chain never does.  Tests: the program above as a run test; the alias, method
and function forms, in one file and in two.

### asm: a `.arch` that switches instruction set mid-file assembles both into one object of the last one — 🟡 IN PROGRESS (claimed 2026-12-07, work-6, self-drive batch); was 🔴 OPEN, DECIDED 2026-12-07: (b) (major: a silent wrong object; found 2026-12-07, work-3's review of the late-format change; pre-existing)

bnas reads every `.arch` naming an instruction set as a switch to it (parse_arch.bn's parseArchDirective; `SetArch`
changes the word size too), and AssembleFile resolves the fixups and writes the object with the LAST instruction
set's resolver and writer.  So `.arch x64`, `ret`, `.arch arm32`, `bx lr` assembles (exit 0) into an ELF32 ARM
object holding x86's `c3` before the ARM `bx lr`, and the reverse into an x86-64 object (probed 2026-12-07 with a
tree bnas).  Since the late-format change, a switch between instruction sets whose objects take different formats
(with no OS named, AArch64's Mach-O against the others' ELF) is an error at the `.arch` line; a switch between two
that agree -- any switch with an OS named, arm32 and x64 with none -- still mixes them silently.  No in-tree `.s`
file switches (each runtime, e2e and memzero file has one `.arch`, matching its -arch / -target); several parser
unit-test files name more than one instruction set (parse_test.bn's word-size test, parse_arch_test.bn,
parse_comment_test.bn, parse_symtype_test.bn) -- check whether any one parser switches.

The fix: a `.arch` that changes an instruction set already chosen (by -arch / the target, or an earlier `.arch`)
is that line's error.  The decision is `.arch aarch64` / `.arch arm64` in arm32 code, which bnas reads as a switch
to AArch64 on purpose (parse_arch.bn's comment), where clang reads them as ARMv8-A (that comment; clang -target
armv7-none-eabi takes `.arch aarch64` before ARM code, probed 2026-12-07).  (a) The error for them too: they name
another instruction set.  (b) Read them as ARMv8-A in arm32 code, as clang does, and the error for the x64 names.
Recommendation: (b) -- bnas reads ARM architecture names as clang does, and a file clang assembles as ARM code would
otherwise be rejected.  Decided 2026-12-07 (user: "for 1., doing as clang does seems fine."): (b).  Also: AssembleFile's comment "An explicit arch name overrides the file's `.arch`" is wrong
today (the directive wins); with the fix a conflicting directive is the error, and the comment should say so.

### spec: a string literal on the line after one continues it, which the spec does not say — 🔴 NEEDS DECISION (found 2026-12-07, temp-4, the bnfmt `;` fix; split from that entry, now done)

The parser joins a string literal to one on the next line, dropping the semicolon §5.13 inserts at the newline
(parse_primary.bn; an explicit `;` still ends the statement), and the tree's code relies on it (every multi-line
string run in a test).  The spec says neither: its grammar has `string_literal { string_literal }` (PrimaryExpr), and
§5.13 inserts a semicolon after a string literal at a newline, with no exception for a string literal on the next
line.  Options: (a) state the parser's rule in §5.13 -- no semicolon at a newline between two string literals -- with
a rule ID and conformance tests; (b) make the parser follow §5.13 as written, and the tree's string runs over lines
with it.  Recommendation: (a), the rule the tree is written to.  bnfmt keeps the `;` either way (binate `c9aabee8e`).

### A `len` head inside an imported generic is typed by the importing package's function of the same name: a compiler panic — 🟡 IN PROGRESS (claimed 2026-12-07, temp-5, self-drive batch); was 🔴 OPEN MAJOR (an internal compiler panic on a valid program; found 2026-12-06, temp-5, review of the instance-derivation head change; reproduced with a compiler built from binate main `a4839eb61`; pre-existing)

With `q.bni` declaring `func f(x int) [3]int` and `type Box[X any] struct { a [len(f(1))]X }`, a main package with
`var B q.Box[int]` and its own `func f(x int) [5]int` panics bnc with "internal error: a len operand's type differs
from its head's", main's f declared before B or after it; with main's function renamed it compiles.  calleeResult's
funcNotDefined looks the callee's name up in the batch being checked, with no check of the package the operand is
in (methodNotDefined checks `curPkgPath == b.Pkg`), so the head inside q's generic is typed by main's f, and the
operand's later check, typed by q's f, disagrees.  Where a head is typed alone, unchecked (a resolution of an
instance's types for its identity alone), the same capture would give the instance a wrong type silently; no such
case was found (probes of imported generics' method copies, impl probes, interface conversions).  Fix: take the
batch's functions only for an operand of the batch's own package, in funcNotDefined and calleeResult's other batch
lookups; a run test with the program above.
Also (found 2026-12-07, temp-5, review of that guard): enterPackageDecl moves to the package's scope but leaves
`c.curPkgPath` as it was, so one of the batch's declarations resolved on demand inside an imported generic's build is
checked as that package's code.  With the guard alone, valid programs are then rejected (`var C q.Box[V]` with q's
`type Box[X any] struct { a [sizeof(X)]int8 }`, then `type V struct { a [len(h(nil))]int8 }` and `func h(p
*([sizeof(V)]int8)) [4]int`: "cyclic type definition involving `V`"); and on main a generic of the batch named
there resolves as the imported package's, silently: `var B q.Box[W]`, `type W struct { a [len(P.a)]int8 }`, `type
Pair[T any] struct { a [2]T }` and `var P Pair[int]`, with q declaring its own Pair of `[7]T`, prints `len(B.a),
len(P.a)` as `7 2`, not `2 2`.  The batch's by-name fallbacks (batchVarOnDemand, batchFuncOnDemand,
batchConstOnDemand) also run from another package's code: main's `var panic = len(B.a) * 10`, with q's length
reading the predeclared `panic`, is a false "the type of `panic` is needed while the package's types are collected".
Fix, as well: enterPackageDecl makes the package of the scope it enters current, leavePackageDecl restores it, and
those fallbacks run only for the batch's own code.
It lets a package call another package's private method too: an invalid program is accepted (MAJOR; found
2026-12-07, work-6, self-drive batch).  With q's `.bni` declaring `type Box[U any] struct { a [sizeof(U)]uint8 }`
and q's `.bn` alone `func (b Box[U]) h(x int) [3]int`, main's `var bw q.Box[X]`, `var bi q.Box[int]`, `type X
struct { b [K]uint8 }` and `const K = 16 + len(bi.h(0))`, in that order, compile and print 19 (with `bi` declared
before `bw`, it is "undefined: h"): K is checked inside Box[X]'s build with q current, so methodHiddenHere takes h
for q's own.  With the fix, `bw.h(0)` there (the instance being built) is "undefined: h" too (instanceGetsMember,
check_member_read.bn): add that case to TestMemberReadInstanceLacksMember, and the program above as an error test.
Two more symptoms, valid programs rejected (found 2026-12-07, work-6, a review of the instance-member change): with
p's `.bni` declaring `type Box[U any] struct { a [sizeof(U)]uint8 }` and `func F() int`, p's `.bn` `func (b Box[U])
zz(x int) [3]int`, `var bw Box[X]`, `type X struct { w q.W[Y] }` (q's `type W[U any] struct { a [sizeof(U)]uint8
}`), `type Y struct { b [K]uint8 }` and `const K = 16 + len(bw.zz(0))` is "undefined: zz" -- inside q.W[Y]'s build
instanceGetsMember compares zz's package, p, with q (with that change; a cycle before it) -- where the same with a
generic of p's own in place of q.W compiles and prints 19; and with `var w q.W[X]` declared before `var bw Box[X]`
(X holding `[K]uint8`, F returning `K + len(w.a)`), the error is "Box is not a generic type" (on main too).  Add
both as error-free tests.

### At the REPL, a `len` head in a generic an earlier input declared is typed by a later input's function of the same name: a compiler panic — 🟡 IN PROGRESS (claimed 2026-12-07, temp-5, self-drive batch); was 🔴 OPEN MAJOR (an internal compiler panic on valid input; found 2026-12-07, temp-5, review of the fix of "A `len` head inside an imported generic is typed by the importing package's function"; reproduced with a bni whose checker has that fix and with one whose checker does not; pre-existing)

At `bni -repl <module>`, the inputs

    func f(x int) [3]int { var r [3]int; return r }
    type Box[X any] struct { a [len(f(1))]X }
    func f(x Box[int]) [5]int { var r [5]int; return r }

panic at the third: "internal error: a len operand's type differs from its head's".  The third input's signature
builds Box[int].  Box's body resolves its names in a view of the session as of its own input (viewedScope,
check_repl_versions.bn), where f is the first input's ([3]int), but the head of `len(f(1))` comes from
funcNotDefined (check_var_head.bn), which finds the batch's f by name -- the third input's, whose signature is
being resolved (FuncsDefining).  The batch's by-name fallbacks serve only code of the batch's package, and every
input is the session's package, so the guard does not tell an earlier input's generic from the current input's
code.  The other fallbacks (batchVarOnDemand, batchFuncOnDemand, batchConstOnDemand, methodNotDefined,
batchMethodOnDemand) likely have the same gap (not probed).  Fix: the fallbacks serve only code that resolves its
names in the batch's own scope -- the package scope, or at the REPL a view of it as of the generation being
checked -- not in a view of an earlier generation, whose names mean what they meant where the generic was
declared.  Tests: a REPL unit test of the inputs above, and of the forms reading a variable, a constant and a
method.

### At the REPL, an input that shadows a predeclared name changes what an earlier generic reads — 🟡 IN PROGRESS (claimed 2026-12-07, work-5 / temp-5) MAJOR (a generic's layout changes silently, and valid inputs are rejected; found 2026-12-07, temp-5, review of the fix of "At the REPL, a `len` head in a generic an earlier input declared is typed by a later input's function"; reproduced with a bni whose checker has neither that fix nor the one before it; pre-existing)

A generic declared at the prompt resolves its names in a view of the session as of its input (viewedScope,
check_repl_versions.bn), so that its instances read what it read.  A name its input resolved in the universe (a
predeclared type, function or constant) is no binding of the session, so once a later input declares it, the
view's lookup -- lookupAtGen's last `return cur`, for a name the generation did not bind -- gives the new one:

    type Box[X any] struct { a [sizeof(int8)]X }
    type int8 struct { q [5]byte }
    var b Box[byte]

makes len(b.a) 5, where Box was declared when int8 was the predeclared type (1), and no shadow of int8 is reported.
With `type ( W struct { b Box[byte] }; int8 [5]byte )` after a `type int8 [3]byte`, an instance formed in the group
reads 3 and one formed later 5: the layout depends on when an instance is first formed.  Valid inputs are rejected:
`func gg[T any](b bool) int { if b { panic("x") }; return 1 }`, then `func panic(x int) int { return 7 }`, then
`gg[int](false)` reports "cannot assign [1]readonly uint8 to int (in gg[int], ...)" though the second input's warning
says existing callers keep the old definition; with `const panic = 3` it is "cannot call non-function", and no
shadow is reported.  Fix: in a view, a name its generation resolved outside the session -- no session binding of a
generation at or before it, and no version -- resolves in the session scope's parent (the universe), not to the
binding now.  Check it against lookupAtGen's other case of a name the generation did not bind, a type defined since
(a forward-declared type), which keeps reading the binding now.  Tests: the inputs above, in a checker unit test
(sessionChecker / replCheckDecl, check_repl_versions_test.bn) and a repl test.

### The checker panics on a `len` operand whose head type holds an alias reading the constant being resolved — 🟡 IN PROGRESS (claimed 2026-12-07, work-5 / temp-5) MAJOR (an internal compiler panic on a valid program; found 2026-12-04, temp-5, review of the `.bni` head change; reproduced on binate main `8c0102d00`; pre-existing)

`type T2 = [K]uint8` with `const K = 16 + len([3]T2{})` panics bnc with "internal error: a len operand's type
differs from its head's" (drainLenChecks, check_len_head.bn), and so does `func F(x int) [3]T2` with `const K =
16 + len(F(1))`; with `type T2 [K]uint8` (a named type, not an alias) both give 19, as the spec says
(decl.var.type-acyclic: `len(e)` needs only the array its length is read from, through an alias too).  In a
`.bni` the literal form panics too, and the call form is "invalid recursive type alias T2".  Likely cause (not
traced): the head type is formed while K is resolved, the alias's target not resolved yet, and the operand checked
later has `[3][19]uint8`, so the later check's identity test against the head fails.  Fix: needs investigation --
the head's element type should be the alias as resolved once K is, or the later check should compare only what the
length read (the outer array).  Test: the two programs above as run tests.
Also (found 2026-12-07, temp-5, review of the `.bni` len head type change; reproduced on binate main `a9ae8d2c6`):
an invalid program of the same shape panics the same way where it should report its cycle -- `const K = len(S{})`
with `type S = [K]int`, in a `.bn` and in a `.bni`, and in a `.bn` `const K = len(S{})` with `type S = GB[T2]`,
`type GB[E any] [sizeof(E)]uint8` and `type T2 struct { d [K]uint8 }` (its `.bni` reports "invalid recursive type
alias S" and a length error).  With `type S [K]int`, no alias, the `.bn` reports "cyclic type definition involving
`S`".  Test: those programs as error tests.
Investigated (2026-12-07, temp-5, self-drive batch; unclaimed as too large for the batch): in every form the head
type's resolution (initHeadType, resolveTypeExpr) names the alias while its declaration is being resolved and reports
"invalid recursive type alias" (resolvePendingAliasNamed), and resolveTypeName then gives `void`, not the error
type; lenQueuedHead queues the head holding it (`void` for `S{}`, `[3]void` for `[3]T2{}`), and drainLenChecks
panics before any error is printed.  In the invalid programs only the queued head is wrong; in the valid ones the
error is false too: the alias is in the element of the array the length reads, off its chain.  More valid forms
panic the same way: the constant declared first (types are collected first), the alias reached through one on the
chain (`type S = [3]T2`, `const K = 16 + len(S{})`), a struct alias (`type T2 = struct { d [K]uint8 }`), and a
`.bn` type's length (`type U struct { a [len([3]T2{})]int8 }`, `const K = 16 + sizeof(U)`; its `.bni` form gives
19).  A named type works because its placeholder keeps its identity and gets its underlying type later; an alias's
placeholder is replaced by a new alias type when it is resolved, so a head formed with it never matches.
Proposed fix: form a `len` head along its chain alone -- an array's length, an alias's declared target (its
declaration's type expression in its scope, the alias not resolved), `readonly`, parentheses -- leaving out the
element of the array the length reads, for a composite literal's, a cast's and a call's result type (a result
resolved for a head that way is not kept); have the by-name walk read ahead only that chain's reads
(collectLenHeadReads collects the whole type expression's, so a pending alias in the element is resolved first and
reads the constant); and have drainLenChecks compare such a head's chain with the operand's type, not the whole
type.  A cycle through the chain (`type S = [K]int`) is then the constant's, as with a named type.

Also (found 2026-12-07, temp-5, a review of the len head generic-result change; the same with a bnc built before the
len head chain change): the alias reached through a generic type's instance's type argument, behind a pointer,
panics the same way -- `type GB[E any] [sizeof(E)]uint8`, `type T2 = [K]uint8`, `const K = 16 + len(GB[*T2]{})` (K
is 24 on a 64-bit target).

### A `len` operand's head of a named type resolves the named type in full: false cycles where the length reads only its array — 🟡 IN PROGRESS (claimed 2026-12-07, temp-5, self-drive batch); was 🔴 OPEN (false rejection of valid programs; pre-existing; found 2026-12-07, temp-5, probing beside the alias entry above)

Spec decl.var.type-acyclic: "`len(e)` needs only the array its length is read from — through a named type's
underlying type, an alias or `readonly` — not the types that array holds".  Two valid programs are rejected:
`type S [3][len(S{})]int8` ("cyclic type definition involving `S`": the inner length reads only S's own `[3]`,
so S is a `[3][3]int8`); and `type T2 = [K]uint8`, `type S [3]T2`, `const K = 16 + len(S{})` ("invalid
recursive type alias T2": K is 19).  With `type T2 [K]uint8` the second gives 19.  Cause: a head of a named type
is read for its declaration (readHeadType from collectLenHeadReads / addHeadTypeName; a `.bni` constant's hdeps,
stepBniType with k.head), which collects the type -- its underlying type resolved in full, the element included
-- and lenChainType resolves a named type in full.  Fix: follow a named type not collected yet (its name bound to
its placeholder) along its declaration's chain, as an alias on the chain is followed (lenChainType,
collectLenChainReads, stepHeadAlias), and have lenChainMatches go through a named type's underlying type.  Test:
both programs as unit tests (check_len_chain_test.bn), in a `.bn` and in a `.bni`.

More forms (found 2026-12-07, temp-5, a review of the len head chain change; the same before it): with `type T2 =
[K]uint8` and `type A [3]T2`, `const K = 16 + len(X)` is "invalid recursive type alias T2" for X `A{}`, `F()`
returning A, `Id[A]()` and `func() A { ... }()`, and with `type GA[E any] [3]E` for `GA[T2]{}`, `Id[GA[T2]]()` and
`G[T2]()` returning `GA[T]` -- each is 19 (with a struct T2 holding `[K]uint8` they are accepted already).  A long
chain of named array types each of whose lengths' heads reaches the next through a call, a function literal or an
instance (`type A0 [len(F0())]int8` with `func F0() A1`, ...) overflows the stack at 5000 links; a chain of
composite literals of them (`len(A1{})`) resolves.  (The variable forms are the entry below's.)

In a `.bni` too (found 2026-12-07, a review of the `.bni` method-head walk): `type T<i> [len(F<i>())]int8` with `func
F<i>() T<i+1>`, and with a method of a variable returning the next type, crash bnc at 2000 / 6000 links.

### A `len` operand that is a variable whose type holds an alias reading the length is a false cycle — ⏸ BACK-BURNERED (2026-12-07, temp-5, self-drive batch: the attempt below needs a design call first, work kept unlanded by that session); was 🔴 OPEN (false rejection of valid programs; pre-existing; found 2026-12-07, temp-5, a review of the len head chain change; the compiler before that change rejects them the same way)

Spec decl.var.type-acyclic: `len(e)` needs only the array its length is read from, not the types that array holds.
`type J = [len(V)]int8` with `var V = [3]J{}` or `var V [3]J` is "invalid recursive type alias J", and with `var V
[3]J` declared first "variable type cycle involving `V`"; J is a `[3]int8`.  With `type J [len(V)]int8`, a named
type, or a struct holding the length (`type S struct { x [len(V)]int8 }`, `var V = [3]S{}`), the length is 3.
Likely cause (not traced): V's type -- declared, or its initializer's head type -- is resolved in full, J included,
while J's length reads V.  Fix: type a variable read as a `len` operand along the chain its length reads, as a head
is (lenChainType): its declared type, or its initializer's head type, along that chain, its full type left to its
own turn.  Test: the three programs as unit tests and a conformance test.

Through a named type too (found 2026-12-07, temp-5, a review of the len head chain change; the same before it): with
`type T2 = [K]uint8` and `type A [3]T2`, `var V A` and `const K = 16 + len(V)` is "invalid recursive type alias T2"
(K is 19), and a long chain of named array types whose lengths read the next type's variable (`type A0
[len(V0)]int8` with `var V0 A1`, ...) overflows the stack at 5000 links.

And a variable typed by its initializer's head through a generic (found 2026-12-07, temp-5, a review of the len head
chain change; the same before it): `var V = [len(GA[int]{})]int{}` with `type GA[E any] [3][len(V)]E` is "cyclic type
definition involving `GA`", whichever is declared first, and the same with a call's head; V is a `[3]int`.  With a
named type for GA (`type S [3][len(V)]int`), or V declared `[len(GA[int]{})]int`, it is accepted.

Attempt (2026-12-07, temp-5; not landed): `checkerEnv.Len` and a constant's `lenArgType` type a variable of the
batch or of a `.bni` not bound yet by its declared type's chain (lenChainType) or its initializer's head's
(initHeadType with chain), kept per declaration; the by-name walks read `len(V)` as V's chain (a new readHeadVar /
byNameHeadVar), and the `.bni` constant step pushes a variable's chain instead of defining it.  That makes every
form above compile (the `.bn` and `.bni` element forms, K = 19 through a named type, a call's and a cast's head),
and a 6000-link chain `type A<i> [len(V<i>)]int8` / `var V<i> A<i+1>` resolves with no recursion.  What is
open: a variable named again inside its own chain.  Falling back to the ordinary read there resolves V in full
nested inside the chain, which changes what other declarations see (`func f() [len(W)]int` with `var W
[len(f())]int` reports "undefined: f"; `var t = mk()` with `func mk() [len(t)]int` reports the "declare its
type" error, not t's cycle).  Reporting V's cycle there directly bypasses the layout waits (declReadWaits,
demand frames: the TestLayoutWaitVar* programs get a false "variable type cycle involving `Q`") and names V where
the tests pin the type (`var V S` with `type S [len(V)]int`: "cyclic type definition involving `S`").  A likely
design: compute the chain in the framing defineVarOnDemand gives a head (enterDeclResolution, a demand frame,
VarsHeadTyping), so a self-read takes the established branch and its waits; and a decision on which member a
cycle through a variable and a type is named by when the chain closes it.

### A float constant past its type's largest finite value is accepted as an infinity: `var y float64 = 1e400` is +Inf — 🔴 NEEDS DECISION (a spec question; found 2026-11-30, temp-5, by a review of the untyped-receiver fix, which only inherits it; reproduced with binate main `e355fc980` plus that fix, which does not touch float constants; pre-existing)

`var y float64 = 1e400`, `var f float32 = 1e39` and `x := -1e400` compile, and print +Inf, +Inf and -Inf (LLVM;
the review saw the same on native and the VM).  §6.7 `const.overflow` says assigning a constant to a type that
cannot hold its value is a compile-time error, and §6.5 `const.float.untyped` says there is no infinity literal, but
neither says what "hold" means for a float constant, which is rounded to its type as a matter of course (0.1).
Question: is a float constant whose value rounds past the type's largest finite value an error (recommended: it
would be the one way to write an infinity, which §6.5 rules out), and is one that rounds to zero (`1e-400`) allowed?
Fix if so: a range check where an untyped float constant takes a float type (assignment, default type, constant
conversion), with conformance error tests for float32 and float64 and the spec sentence.

### Run-time stack exhaustion is unspecified: not a defined panic, not undefined behaviour, not an implementation limit -- and the modes fail differently — 🔴 NEEDS DECISION (found 2026-11-03, work-1, review of the spec §18 deep-free note)

Chapter 21 says nothing about a program exhausting its stack at run time (deep recursion, or freeing a deep
structure, spec §18.2's note): it is not a defined panic (§21.8), not listed as undefined behaviour (§21.6), and not
an implementation limit (§21.4's rows are compile-time limits with a diagnostic, `conf.implementation.limits`).
The modes differ: compiled code (LLVM and native) dies with SIGSEGV (rc=139) and no message, the VM reports a
fatal "stack overflow" panic (rc=134).  Choice: make it a defined fatal error with a diagnostic in every mode (a
guard page / stack probe in compiled code), or catalogue it as implementation-defined -- a §21.4-style row whose
form is mode-dependent, like §21.5's -- or undefined behaviour.

### A diagnostic names a type from another package by its bare name: ambiguous where the package being checked has a type of that name — 🟡 IN PROGRESS (claimed 2026-12-07, work-6, self-drive batch); was 🔴 OPEN (minor: a misleading message; found 2026-11-14, temp-5, the sibling-constraint fix; pre-existing)

In conformance 12-generics/221, package app declares its own `interface Tag[T any]`, and `var g *glib.Getter[*X]`
(glib's Getter is constrained by glib's Tag) is rejected with "type argument *X does not satisfy constraint
Tag[[8]uint8]": glib's Tag named `Tag`, which in app means app's own.  Messages print types with `TypeName()`
(types/type_name.bn), which drops a named type's package by design ("Package", not "pkg/binate/loader.Package").
Proposed fix: name a type declared in another package with its package's name (`glib.Tag`), at least when the
package being checked declares or imports a type of the same name -- in reportConstraintMiss (check_generic.bn)
and, if taken generally, in every message that names a type; the general form changes many conformance `.error`
regexes.

### CI red: the slow lanes hit their job time limits — unit int-int shards, conformance int-int and comp-comp-comp — 🟡 IN PROGRESS on option (a) (claimed 2026-10-28, work-3; user: "both", then "(a)") (filed 2026-10-28, work-3)

Unit run 40643666280 (at f7e99b80b): builder-comp-int-int shards 3, 5 and 6 of 12 cancelled at the 45-minute limit.
Conformance run 40645707398 (at 5e54b7554): all six builder-comp-int-int shards and builder-comp-comp-comp cancelled at
their limits.

**Findings (2026-10-28, work-3): the int-int lanes' fixed per-test cost has risen ~2.5-3x since late September; the
suites grew ~20% in the same span.**
- Conformance int-int (6 shards, 30-min cap; sharded by `562b4cbba` to fit): shards took 15-23 min on 09-15 and
  17-29 min through 09-25; some hit the cap from 09-26, and in every run sampled since 09-29 every shard has (one
  29-min success on 09-29), so the lane has not completed for a month.  Per test (shard 1's first 40, from the job
  logs): ~2.0-2.5 s through 09-28, 4.0 s on 09-30, ~5.0 s from 10-11, 6.4 s in run 40776545497 (10-28), where
  001_hello alone takes 6 s.  Conformance entries grew 2553 -> 3068 (+20%) over 09-28 -> 10-28.  A shard now gets
  through 230-400 tests before the cap; in September one ran ~570 in 20 min.
- Unit int-int (12 shards, 45-min cap): shards took 3-13 min in September (one outlier at 27-30) and 8-45 min by
  10-14, the same factor.
- The per-test cost is the OUTER bni loading cmd/bni: the int-int runner has it parse, check, IR-gen, optimize and
  lower cmd/bni's whole import cone for every test.  Locally an int-int 001_hello takes 2.25 s of CPU, 91% of it in
  Interp.LoadProgram and 8% running the program; a plain int run takes 0.01 s.  At 19772cd6b (09-27) it took
  1.24 s.  cmd/bni's cone grew 92k -> 121k lines (62 -> 66 packages), 1.31x, while the load's phases grew 2-5x
  (macOS `sample`, 1-ms samples, 09-27 -> HEAD): IR-gen 258 -> 669 (overlayFileImports 86 -> 281), VM lowering
  381 -> 1050 (IR passes 282 -> 578; lowerFunc 78 -> 371, of which assignSlots, new in e38f2cbf0 on 10-24, is
  155), import / struct registration 108 -> 415 (RegisterPkgImports, registerAllStructTypes).  Parse and check
  are not comparable: the 09-27 sample missed the start of the run.  Turning every IR pass off saves ~15%.
- Not looked at: comp-comp-comp (one 30-min shard; 20-30 min since late September, cancelled about half the
  time).  CI's gen1 build also went from 76-89 s to 180-212 s over the same span.

**Progress on (a)** (int-int conformance/001_hello, instructions retired, perf/ab-binaries.sh, median of 5):
- binate `331ebd2ea` (landed 2026-10-29): irgen caches overlayFileImports' alias maps per base and import list
  instead of rebuilding one per declaration per pass — 36.76G -> 31.40G (-14.6%).
- binate `7502003fd` (landed 2026-10-29): mem2reg reads each alloca's uses from one use index, and its stacks and
  lists, and the dominator tree's postorder walk and IteratedDF worklist, are vecs — 32.43G -> 31.35G (-3.3%).
  (The tree itself grew between the two: the base went 31.40G -> 32.43G with a day of upstream commits.)
- binate `140629e75` (landed 2026-10-29): load forwarding coalesces all slices' extracts together, and applyRLE
  places each materializing load through a per-block position map — 31.58G -> 31.00G (-1.9%).
- binate `9bbe8a2f7` (landed 2026-10-29): Module.Structs grows through a vec builder and is looked up through a
  name index (ir.RegisterModuleStruct / StructIndexLookup) — 31.12G -> 30.30G (-2.6%).
- binate `0e054dc10` (landed 2026-10-30): load forwarding's pad check follows pad-to-pad entries (an inlined
  callee's pad chains into its call site's; a multi-block pad's later blocks) and ignores pads no fault point reaches
  — sound before (a call-site pad's fault points all lay in its inlined body) but needed once pads are shared;
  compiled code changes (more forwarding, 134 conformance tests), all passing on LLVM / native aa64 / VM.
- binate `461ecfd0e` (landed 2026-10-30; user: "let's pursue that"): fault ops whose live set matches the last pad's
  share it — 30.33G -> 25.32G (-16.5%); compiled output identical after renumbering value ids.
- binate `5aa43b358`, `746754eed`, `b61059d79` (landed 2026-10-30; user: "let's keep going"): the named-type
  pre-registration passes build a declaration's qualified name only for a type they register (-2.6%);
  Module.Consts grows through a vec (ir.RegisterModuleConst / TruncateModuleConsts) instead of an Append copy per
  constant (-1.0%); BC_FUNC_HANDLE memoizes each site's extern lookup until the next RegisterExtern, where every
  release of a struct with a dtor probed the extern table and missed (~300k probes per run) (-0.3%).  Together
  26.41G -> 25.38G (-3.9%, median of 9); compiled output identical.
- Negative result (not landed): replacing pickSlots' lowest-free-slot linear scan with two heaps made the load
  4.2% SLOWER — pickSlots went from 65 to 188 of ~4000 samples.  The scan is short on real functions, and each
  heap level costs several out-of-line vec Get/Set calls.  Don't retry it in that form.
- binate `9beabc2bb` (landed 2026-10-30; user: "go ahead with opaqueRulesKept"): the checker keeps the types whose
  by-value structure reaches no opaque candidate (Checker.OpaqueFree), so the by-value opaque walk answers for them
  without re-walking a large pointee (`c @Checker`) at every declaration; every Underlying write goes through
  setUnderlying, which empties the set on a clear or replacement -- 25.43G -> 24.96G (-1.8%, median of 9).
- binate `b3ca1e996` (landed 2026-10-31): the loader reads a source file straight into a buffer of its fstat size.
  Not a speed-up (sys time 0.115 s median either way): the profile's `read` samples were not the syscall count,
  which the change cuts by only a few hundred for cmd/bni's cone.  Landed for the exact-size buffers.
- The unit int-int lane is limited by test execution, not load: at `3fdd773a9` ten of twelve shards took 11-37 min
  and shards 3 and 6 still hit the 45-min cap; shard 6 runs pkg/binate/check's ~1800 tests doubly interpreted.
  Fixing it is a sharding change (balance by measured time or split a heavy package's tests), the user's call.
- binate `4dcba7e9d`, `c17fbf62c` (landed 2026-10-31; user: "keep working through the constant-factor
  candidates"): the rewrite after mem2reg / load forwarding / field forwarding / slice-extract coalescing checks
  each operand in its own walk instead of a second whole-function walk (-0.64%), and applyPromotion keeps a
  block that gains and loses nothing instead of rebuilding it (-0.70%) -- 25.56G -> 25.24G (-1.25%, median of 9);
  compiled output identical.
- binate `4021da218`, `58bff26c4` (landed 2026-11-01): the VM slot planner's lowest-free-slot search scans the
  table's items instead of growing it a step at a time (-0.65%), and its liveness walk reads instruction ids from a
  flat table built with the plan (-0.24%); builder-comp-int 3816/0.
- Total so far ~40% fewer instructions per int-int test (the per-change ratios compounded).  Check CI's next
  conformance / unit int-int durations before deciding whether shards or caps still need changing.
- Then: irbuild.BlockIndexIn's linear scan (O(blocks^2) in buildSuccsPreds,
  pruneUnreachableBlocks, assertPhiEntriesArePreds), the append-built Preds / dominator children / DF sets in
  iropt/dom.bn, the rest of the VM's slot assignment (assignSlots; pickSlots is ~1.6%), the fault-pad cleanup
  emission in irgen, and the checker's requireFitting size walk (~0.7%).

Decision (2026-11-01; user: "We should do more shards and a longer cap; say, 10 shards and a 60 minute cap or
whatever.  For the unit lane, do we have the ability to shard a single package's tests?"): even after (a), every
conformance int-int shard was cancelled at 30 min having run ~43% of its tests (run at b45e12cd8).  Landed
binate `93e37afc5` (conformance int-int: 10 shards, 60-min cap) and `684a1218a` (unit lanes: pkg/binate/check and
pkg/binate/irgen -- ~1800 and ~800 tests, split out of types / ir without the int-int lane's INTINT_HEAVY entry or
a .split.vm marker -- are test-sharded; a local shard 1/12 ran 220 of their tests).  Option (c) -- one outer bni
loading cmd/bni once for many tests -- was not taken.

Results (2026-11-02): conformance int-int is green -- run 41492044503 at 9473afec6, all 10 shards passed in
30.7-54.0 min (the slowest has 6 min to spare; 12 shards would give margin).  The unit change made the unit int-int
lane worse: test-sharding loads check and irgen under the double VM on EVERY shard, so the shortest shard went
10.8 -> 34.9 min and 8-9 of 12 shards hit the 45-min cap (runs at 5697ae15e / 7e61ac730 / a8e36b6da), against 2 of
12 before (b60abc653).  Reverted: binate `ced393e75`.  Still open:
- Unit int-int: at b60abc653 shard 6/12 had started 759 tests in ~37 min when cancelled, in pkg/binate/check
  (TestExpandBuildBudget), so check whole needs over an hour there.  Landed binate `01b55dccb` (user: "yes"):
  INTINT_PARTS runs check in 6 parts, irgen and link in 2, each part an invocation of its own on a shard of its
  own (a local shard 1/12 ran irgen's part 1 of 2: 405 tests).  Remaining: confirm on the next completed unit run
  that no int-int shard but format's (the next item) passes 45 min; then close this entry.
- Shard 3 of every VM unit lane (builder-comp-int 3/6, builder-comp-comp-int 3/6, builder-comp-int-int 3/12) was
  pkg/binate/format's TestFormatDeepNesting, 96 s natively since binate `b5e5bca15`.  Binate `cb3bb52e6` brings
  the package's unit tests to 7 s natively (54 s before).  Remaining: confirm on the next completed unit run
  that those three shards finish.

**INTINT_PARTS (binate `01b55dccb`) did not fix the unit int-int lane** (CI run 41592909161 at `01b55dccb`, read
2026-11-03, work-3): 8 of its 12 shards were cancelled at the 45-min cap, against 2 before.  Each check part shares its
shard with that shard's light and heavy batches, which run first, so it starts 12-22 min in, and loads check for 6-7
min.  In four of the six parts one test then ran 11-14 min and was still running at the cancel: TestExpandBuildBudget
(a build stopped at 4096 instances), TestBuildBudgetChainOfGenerics (chains of 100 generics),
TestInstanceImplRecursionBounded (an instance recursion bound) and TestPostponedMethodChainAccepted (a chain of 300
generics) -- tests that drive the checker to one of its caps on purpose, cheap compiled, over 10 min each under the
double VM.  Parts 4 and 5 ran 170 and 184 tests in 25 and 22 min and were cut off mid-way.  So the load is not the main
cost (a note here first said it was); the cap-driving tests are.

Measured 2026-11-03 (work-3, binate `7635c907e`, this Mac, user CPU; the double VM's load of check, `--run` matching
no test, 131 s, subtracted): compiled / single VM / double VM -- TestExpandBuildBudget 0.92 s / 62 s / over 85 min
(killed at 90), TestBuildBudgetChainOfGenerics 0.44 s / 21 s / 69 min, TestInstanceImplRecursionBounded 0.08 s / 4.6 s
/ 15.5 min, TestPostponedMethodChainAccepted 0.08 s / 3.8 s / 12 min.  The double VM costs ~200x the single VM, which
costs ~50-70x compiled; CI's runner loads check ~3x slower than this Mac (6-7 min), so two of these take hours each
there, and no sharding fits them in a 45-min shard.  Their sizes are tied to constant caps (MAX_INSTANCES_PER_BUILD
4096, which the spec's §21.4 sets as a floor; MAX_INSTANCE_DEPTH and MAX_BUILD_NESTING 128).  **Decided 2026-11-03** (user: "yes", to skipping them in
the int-int lane only, after timing every check test): binate `ab4a44959` skips there the 13 check tests taking 0.5 s or
more on the single VM (113 of check's 119 s; all fast compiled), via pkg-binate-check.skip.builder-comp-int-int.
INTINT_PARTS stays: check whole would still need ~90 min on CI.  With the skip, each check part (304-305 tests) took 7-9
min of user CPU locally under the double VM, its load included -- ~19-23 min at CI's speed.  Landed binate `d25871bb5`
(2026-11-04, work-3; user: "yes to both", then "wait 8 minutes, then land"): run 41938392436 showed the shards
disagreeing about their share -- the runner listed packages in find's (per-runner) order, so check's part 1 ran on two
shards, neither link part ran, and some light packages ran twice or never -- now sorted; the lane drops format (~325 s
of tests on the single VM), asm/* (macho ~100 min on CI, assemble ~23, elf ~18) and cmd/bnc (~30) by skip-pkg markers;
and its light packages go to the shards by cost (INTINT_LIGHT_COST / INTINT_PART_COST in run.sh), every shard ~32-37
min by the estimates (simulated with a stub runner, under dash too).  In CI run 42065159197 (at
4b685d01b) all 12 int-int shards passed, in 20-41 min, each running what the simulation gave it; check's six parts
took 14-27 min each, so binate `b930dd829` (2026-11-05, work-3; user: "(a)", then "wait 4 minutes, then land") runs
check in seven parts on the shard the six left free, with INTINT_PART_COST from CI's times (check 20, irgen 15, link
20): every shard ~32-36 min by the estimates.  In unit run 42162719837 (at b930dd829) all 12
int-int shards passed in 24-39 min.  The sort (`d25871bb5`) also made builder-comp-comp-int place all of
pkg/binate/check (915 s there) on shard 3/6 every run, past its 30-min job limit; binate `5ebd28e28` (2026-11-06,
work-3; user: "ok", then "yes") splits check's tests across the single-VM lanes' shards (pkg-binate-check.split.vm).
Open: confirm on the next completed unit run that the int-int and single-VM shards finish in time.
2026-11-13 (work-3): in unit runs 43186851510 and 43269624621, 5-6 of the 12 int-int shards ran past the 45-min cap
again, in a part of check or irgen: a check part takes 15-30 min on CI (4.6-9.0 s each on the single VM, so ~150-200x),
and every shard first spent ~6 min loading types and ir in an invocation of their own to run 1/12 of their tests
(single VM: ir's 0.9 s, types' 0.1 s).  binate `907e25509` (user: "We should do 3, and 1") runs types and ir whole,
each on one shard placed by cost (INTINT_WHOLE), and raises the lane's cap to 60 min; the single-VM lanes skip check's
deep and long-chain tests (`236fc20ec`), and so does the arm32 Linux lane (`afa2cf438`): on the Ubuntu 26.04
runner it hit its 30-min cap, check alone taking 789 s under qemu-user; its runner now passes --skip, and check there
runs 2009 tests in 29 s in binate-ci.  Open: confirm on the next unit run.  Option (a), bni's load (user: "open a
todo for 4, though we've already done a bunch of that (not sure if it's regressed; some of the regression may be also
be a tradeoff between execution perf and load latency)"): re-measure int-int 001_hello's CPU and its load phases
against the 10-28 numbers above to see whether the load has regressed since, and weigh the load latency the VM
lowering's IR passes cost the double VM against the execution speed they buy.
2026-11-26 (work-3), the last completed runs (unit 45668153340 at 85f09a605 and 45727539900 at 2b9f00809;
conformance 45668152946 and 45727539888): still red.  (1) Every unit lane failed vm's TestNoLeakAcrossVMLifecycle:
binate `061119420` builds Module.FuncIndex on the first LookupModuleFunc, inside the test's window -- fixed by
another session, binate `32d81ec17`.  (2) One single-VM shard per run (builder-comp-int, builder-comp-comp-int) is
cut ~24 min into check, whose other shards take 10-17 s: check's TestUnnamedBuildKeepsLimits (binate `8eafd6f20`,
landed after the last green run, 11-18) takes 1912 s on the single VM locally (23 s compiled); check's other 2098
tests take ~80 s.  It drives the instance-build limits, like the tests the VM lanes already skip, and is on no skip
list.  (3) One int-int unit shard per run hits its 60-min cap.  The slowest tests there (CI's timestamps):
asm/x64/avx's TestTableShape 1192 s (avx and optab, new 11-24, have no int-int skip-pkg marker, unlike every other
asm/* package), check's five TestIfaceLadder* (320-460 s each; 1-5 s on the single VM), irgen's
TestSharedAliasTypesMapOnce 176 s. (4) Unit lanes over their 30-min caps as a whole: comp-comp (its tests 1233 s:
irgen 212, check 146, after the gen1 and gen2 builds), arm32 Linux (1552 s: irgen 572, check 164, format 143) and
bare metal (1426 s: format 462, check 352). (5) Conformance: int-int 3-5 of 10 shards at the 60-min cap per run;
comp-comp-comp and arm32 Linux at 30.
Landed binate `dfd90afce` (2026-11-26; user: "Apply all three", "Raise caps, more shards"): check's
TestUnnamedBuildKeepsLimits on the VM lanes' skip lists; check's 17 tests taking 0.5 s or more on the single VM on
the int-int list; unit comp-comp and the arm32 lanes, conformance comp-comp-comp and builder-comp_arm32_linux at 45
min; conformance int-int in 12 shards.  (binate `3118536cc` gave asm/x64/avx, optab and evex their int-int markers
meanwhile.)  Open: confirm on the next completed unit and conformance runs, then close this entry.
CI after it (runs on d8dcb90c6, 5d0d35bc0, 5eac8e920, 2026-11-26/27): the single-VM shards, unit int-int (all 12
shards pass, longest 48 min), unit builder-comp-comp (33 min), unit arm32 bare metal (31 min), conformance
comp-comp-comp (25-37 min) and conformance arm32 Linux (LLVM 20-27, native 15-16 min) all fit.  Still over: unit
builder-comp_arm32_linux took 45.2 (cut), 38.4 and 45.0 (cut) min -- gen1 build 8 min, tests 36.7 min on the last,
where irgen's took 805 s; and conformance int-int still has 1-2 of 12 shards cut at 60 min per run (a different
shard each run; the others 36-51 min), so it is the lane's length plus runner variance, not one slow shard.
Landed binate `5041998d2` (2026-11-28; user: "Cap 60", "15 shards"): the unit builder-comp_arm32_linux lane gets
the 60-min cap and conformance int-int runs in 15 shards.  Open: confirm on the next completed unit and
conformance runs, then close this entry.
2026-11-29: the unit builder-comp-comp-comp lane (29.7 min on 2026-11-27) was cut at its 30-min cap at
30.2 min on the run at binate d86fa9204; binate `c3fbab2d1` (user: "yes") gives it 45 min.  Still to confirm
with the rest on the next completed runs.
CI 2026-11-29/30 (five completed unit and four conformance runs, binate 6ba0e65cc .. 495e60106): unit
int-int's longest shard 50.8-58.0 min (cap 60), builder-comp-comp 18.9-32.4 and builder-comp-comp-comp 27.6-33.8
(cap 45), arm32 Linux 20.4-33.4 (cap 60), all inside their caps; conformance int-int's longest of 15 shards
56.2-59.7 min (cap 60, every run passing but with little room) and conformance builder-comp-comp 21.5-23.2 min
but once cut at 30.3 (cap 30).  The arm32 lanes fail on their own (233_err_build_literal_iface_too_large and
asm/parse's TestX64Apx, entries of their own), not on time.
Landed binate `dd4b71d92` (2026-11-30; user: "yes"): conformance builder-comp-comp gets 45 min and int-int runs
in 18 shards.  Open: confirm all of it on the next completed unit and conformance runs, then close this entry.
CI 2026-12-01..03: conformance green on every completed run, int-int's longest of 18 shards 54.0-56.4 min,
builder-comp-comp up to 33.2 and builder-comp-comp-comp up to 39.5 (cap 45) -- the conformance part is done.
Unit: int-int still had 1-2 of 12 shards cut at 60 min on four of the last five runs (59.1-60.3), and one
single-VM shard (builder-comp-comp-int 1/6) once at 30.3 of 30; the unit lanes' other red was vm's leak tests
(binate `3a42e4f75`, fixed by `f5ccb549e`).  Open: the unit int-int lane's length (a decision: more shards cost
every shard its builds and split packages; a longer cap; or more tests on its skip lists).
Landed binate `5cc41e7ee` (2026-12-03; user: "we should look into more test skips for int-int, I guess", then
"wait 8 minutes, then land"): the unit int-int lane also skips each test averaging 15 s or more there in CI runs
47042274700 / 46998251405 / 46844277476 (178 tests, ~108 of ~228 min of its test time; link's 19 Mach-O tests were
28 of its 30 min), which by those runs' times takes the slowest shard from ~60 to ~53 min.  Every shard still
builds for 7-10 min and loads each of its batches for 8-19 min.  Next (user: "then make the placement change"):
link runs whole as a light package, and the light packages go only to the shards that carry no part, so the
part shards skip a second load (~35-40 min per shard by the same logs).
Landed binate `b30b050cf` (2026-12-03; user: "then make the placement change", then "wait 5 minutes, then
land"): check's 7 parts and irgen's 2 run alone on shards 1-9 and the 42 light packages, link among them, share
shards 10-12 (costs from CI's logs; a batch loads ~1 min per 10k lines it imports).  Open: confirm on the next
completed unit run that every int-int shard finishes (expected ~32-38 min), then close this entry.
CI 2026-12-04..06 (unit runs 47293200464 / 47386627231 / 47378743851 / 47716137780 / 47716702638, conformance
47411091088 / 47418655096 / 47716137775 / 47716702624): unit int-int is fixed -- slowest shard 40-44 min of 60 in
all five runs.  Still open: conformance int-int (18 shards) is back at its cap, slowest shard 56-60 min, one shard
cut at 60 in two of the four runs; unit builder-comp-comp-int (6 shards, 30-min cap) takes 28-30 min, two shards
cut in one run.
Landed binate `dd4ede4c8` and `d1b066aa5` (2026-12-07; user: "yes (and fix 213)", then "yes, go ahead"): conformance
int-int runs in 24 shards (~284 tests each; by run 47716702624's times ~22-37 min of tests, ~47 min at most with the
builds), and the single-VM unit lanes skip pkg/binate/format's 14 deep-nest tests, 608 of the package's 635 s on the
single VM locally (two builder-comp-comp-int shards were cut in unit run 47378743851 with 755 s and 635 s of
format).  Open: confirm on the next completed unit and conformance runs, then close this entry.  Each int-int
conformance test's 5-8 s is nearly all the outer bni loading cmd/bni; one outer bni running many tests would remove
that cost, where more shards only spread it: plan-int-int-fork-server.md (user, 2026-12-07: "3: yes" to writing up
the design and its cost; awaiting a decision).
CI 2026-12-07 (unit run 47901477729 at c2caf6d51, conformance 47889657808 at f50034f7b, the first completed runs
with both changes): every lane inside its cap -- conformance int-int's slowest of 24 shards 52.3 min of 60 (the
estimate was ~47), unit int-int's slowest of 12 52.4 of 60 (40-44 in the five runs before), builder-comp-comp-int's
slowest 24.9 of 30.  Both int-int lanes keep ~8 min of room.  Open: the fork-server plan's decision, which would
remove the outer bni's load from each test; then close this entry.

### CI red on main (unit run at binate `8d796d5f6`, 2026-11-09): slow format tests time lanes out, check dies on native aa64 (the NEON test fixed, binate `0d72b73e2`) — 🔴 OPEN (found 2026-11-08, work-3, reading CI; all three still apply at binate `9d84c4643`; not work-3's areas, unclaimed)

- **pkg/binate/format's tests: confirm the lanes no longer time out on the package** -- 🟡 IN PROGRESS (claimed
  2026-11-08, temp-4/session).  The package took ~143 s natively (M-series host; 53 s user CPU), 136 s of it in five
  tests; under QEMU it took 722 s of the bare-metal unit lane's 30-min job, which then timed out, and the single-VM
  lanes' shard 1/6 (builder-comp-int, builder-comp-comp-int) timed out on the package after codegen.  All five are
  fixed (done log, binate `08de98de2` and `2c3c3effa`), and holdsBlock keeps its answer per node (binate
  `0c1dbfcc0`); the package's test binary now runs its 417 tests in ~8.5 s of user CPU locally.  Open: confirm on CI's
  next unit run after binate `0c1dbfcc0` that the lanes no longer time out on the package.
- **Update, unit run at binate `08de98de2` (2026-11-09):** the arm32 NEON test now compiles (binate `0d72b73e2`).
  The bare-metal lane now finishes inside its limit (23.5 min, format 274 s, down from 737 s), failing only on
  check's TestDeepContainerRetypes.  Still timing out: builder-comp-int 1/6 (format 1104 s under the VM, then cut off
  in native/arm32); builder-comp-int 3/6 and builder-comp-comp-int 3/6, cut off inside pkg/binate/check; int-int
  shards 2, 6 and 8 of 12, cut off with no package finished.  native aa64 still dies in check's
  TestDeepTypeLimitAlias.  Conformance, e2e and perf have not finished a run since a GitHub release-download outage
  (HTTP 504) reddened the 710e52d5d set; later runs were all cancelled by newer pushes.
  Since then (2026-11-10, work-3): check's TestDeepTypeLimitAlias passes natively on aa64 (binate `288044551`),
  and check's whole suite passes on the bare-metal lane locally (binate `72a601204`, `be5bcd88d`; done log).

### IR-gen spells every type argument out in an instance's name — instances whose arguments share a type get exponentially long names — 🔴 NEEDS DECISION (found 2026-10-26, work-7, testing the abstract-instance change's shared-argument walk; reproduced on main; pre-existing)

- **Symptom:** `type Pair[A any, B any] struct { a *A; b *B }`, `type P0 = Pair[int, int]`, `type Pk = Pair[P(k-1), P(k-1)]` up to n, and `var x Pn`, with no type error, compiles in 2.6 s at n = 18, 31 s at 22, and more than 120 s at 24 (main at `3b3b6ef2d`); the time is in IR-gen, after the checker.
- **Root cause (from a sample; the name length by reasoning):** IR-gen's `registerModuleTypeDecl` → `ensureInstantiatedType` → `ensureInstantiatedStruct` (recursing), with the time in `instantiationMangledName` → `mangle.LpWriteArgList` / `lpTypeArgNamed`: the mangled name of `Pair[P(k-1), P(k-1)]` writes its argument's name twice, so the name of `Pn` is 2^n long.
- **Needs a decision:** the mangling scheme — a backreference to an argument already written in the name (as the Itanium ABI's substitutions do), or a hash for a long argument list.  Whether `ensureInstantiatedStruct`'s recursion is exponential apart from the name is still to check.
- **Also crashes the linker** (found 2026-11-24, temp-5, review of the type-argument size limit): a doubling chain
  of interface instances (each instance's arguments two of the previous level's) only 8 levels deep makes Apple ld
  assert (`__assert_rtn` in `ld::DynamicAtomFile::makeNamedAtom`), probably on the symbol's length; the struct-only
  variant is exponential in IR-gen's mangling the same way.

### The checker spells an instance's type arguments out in its label — a generic alias nested in itself takes time exponential in the depth — 🔴 OPEN 🟢 LOW, back-burnered 2026-12-07 (work-7 self-drive: several walks, not one) (compile time; found 2026-11-14, work-6, review of plan-irgen-checker-types 5e-2; pre-existing)

- **Symptom:** `type P[T any] = *func(T, T)` and `var g P[P[...P[int]...]]`, n deep, with no type error, compiles
  (`bnc -c`) in 0.13 s at n = 14, 0.75 s at 20, 42 s at 26, and more than 60 s at 40 (binate `d7f9c914e`).  A
  build of binate `5d9459712`, before it, is no faster: 2.7 s at n = 22, against 3.0 s.
- **Cause (from a sample at n = 26):** 2935 of 3077 samples are in `instanceLabel` (check_instance_context.bn),
  called from `newInstWork` (check_instance_body.bn) under `instantiateGenericAlias`: each instance's label
  `P[<arg>]` is built at once with the argument's `TypeName()`, and the argument `*func(X, X)` names X twice, so
  the label at level k is 2^k long.  The entry "IR-gen spells every type argument out in an instance's name" is
  the same shape in IR-gen's mangled names.
- **Proposed fix:** build `InstWork.Label` only when it is used (the instance-context messages read it, and
  checkInstanceBody / rejudgeInstanceSignature are handed it -- check what they do with it), then see whether
  anything after it (IR-gen's mapping of the substituted `*func` type) is still exponential.
- **Found (2026-12-07, work-7 self-drive):** the label is one of several walks that double with each level.
  Spelling a label only when a message needs it, and having `exportOwners` (check_instance_lenders.bn) enter every
  type once (written, not landed), cut the checker's time 5-15x (a global at n = 22: 13.6 s to 2.2 s, a bnc built
  from binate main `c2caf6d51` against one with both changes), but it still doubles: `types.MentionsSelf`
  (`selfSearch`, under `typeListMentionsSelf` at each instantiation) has no visited set; `identicalWalk` stops
  early only on the same object, and each resolution of the alias's target makes fresh types, so an alias-cache
  hit (`lookupAliasInstantiation` -> `entryByArgs` -> `funcInstKeyEq`) and an assignment's identity check walk
  every node; and the checker's readonly walk (`readonlyStep` / `pushReadonlyPair`) and `sigTypeStep` do the
  same.  A local with uses (assigned, passed, stored in an array) takes 22 s at n = 22 with both changes.  After
  the checker, IR-gen's `irTypeFromChecker` / `irFuncFromChecker` / `MakeFuncValueType` have no cache per type
  (0.36 / 2.28 / 7.36 s at n = 20 / 22 / 24).
- **Fix:** every walk over a type's parts enters a type once (an identity visited set; for `identicalWalk` the
  pairs already compared), and IR-gen caches its conversion by type identity; tests at 40 levels with a global,
  a local with uses and a generic body, and a conformance test compiling such a program around 30 levels deep.

### Postponed abstract instances: three small gaps — a size check that does not enter them, a REPL rollback that keeps a build, and a possible missed opaque check — 🔴 OPEN (minor; found 2026-10-26, work-7, reviews of the abstract-instance change, binate `3fc098581`)

- `partTooLarge` does not enter a postponed instance, so it can miss a too-large part reached only through one —
  something like `[1 << 62]U`, U := `*T`, in a generic that is never instantiated.
- REPL: a postponed instance that existed before a tentative check and is built inside it keeps that build after
  the check is rolled back.  Whether that can change a later answer is not established.
- Unverified (a review's low-confidence report; not reproduced): an instance still waiting for its layout when
  checkValueEmbedding runs (before finishDeclBatch) is not counted as opaque at the declaration, and since
  pointeeEmbedsOpaque stops at an instance whose type arguments cannot bring an opaque type in, a later `*G[...]`
  would not judge it again — an opaque type held by value could be accepted.  Needs a repro attempt first.

### A constant read while it is being resolved, where its value is not needed, is a false constant definition cycle — 🟡 IN PROGRESS (claimed 2026-11-04, temp-5, with the placeholder-reads entries, per explorations/plan-placeholder-reads.md) (minor: valid programs rejected; found 2026-10-31, work-7, testing the fix for constants resolved without a value and by its review; reproduced on main at binate `e595ee5bb`; pre-existing)

The programs it was filed for (x1-x3 of explorations/plan-placeholder-reads.md) are right since binate
`5568bf8c2`: x1 and x3 compile, and x2 is a cycle (spec decl.const.acyclic).  `const K = len(v.m(K))` with `var
v T` and `func (t T) m(x int) [3]int` compiles since binate `bea49c260`, a group's member `A = len([iota +
1]int{}) + len(f(B))` followed by a bare member `B` since binate `e2f9c012c`, and `const K = 16 + len(mv.h(K))`
first resolved inside an instance's build since binate `897297bf8` (claude-todo-done.md).
With `type U struct { u [K]uint8 }` and `type T2 struct { d [K]uint8 }`, in that order, `const K = 16 +
len([3]T2{})` compiles (19) since binate `1569db8e2` (claude-todo-done.md): a head literal needs only its type's
declaration (as a signature needs only a named type's: the user's decision of 2026-11-01, in "A type whose array
length reads a variable of that type").  So does `const K = 16 + len(bit_cast([3]T2, [3]T2{}))` since binate
`72f27138d`: a head bit_cast needs only its type, not its layout.
Left, each with U, reading K, declared before T2 (on binate main `72f27138d`):
- A `.bni` with a named head type (found 2026-12-04, review of binate `7155cbe31`, which made the form above 19 in a
  `.bni`; the same on its parent): with `type S [3]T2`, `const K = 16 + len(S{})` is the K cycle and length errors
  at U and T2, where the `.bn` gives 19.  Likely (not traced): the constant's type dependencies take the head's own
  named type S (collectBniConstTypeNames), and resolving S resolves what it holds, T2, which reads K.
Fix: each needs T2's declaration only; a conformance test with each fix.

### A long chain of interfaces whose methods' result lengths each call the next variable's method crashes bnc (stack overflow) — 🔴 OPEN (minor: a crash on a deep program; found 2026-12-07, temp-5, a review of the `.bni` method-head walk; the same on main)

`interface I<i> { M() [len(V<i+1>.M())]int8 }`, `var V<i> *I<i>`, `const Z = len(V0.M())` crashes bnc (stack overflow)
at 6000 links, in a `.bn` and in a `.bni`.  Rechecked 2026-12-07 (work-1) with a bnc built from the batch landed at
binate main `b95356b0c`, where such a call has a head (binate `b05fbd053`): in a `.bn`, 1,000 links compile and 3,000
crash, as before it.  The by-name walk should read the head ahead, as it reads a declared method's (methodHeadMaybe,
pushMethodHeadFrom, pushBniMethodHeadFrom); a deep unit test of both.

### An instance first built while a generic function's signature is derived judges what its array lengths' literals form as derived: a too-large interface instance is accepted — 🔴 OPEN (minor: ill-typed code that is never compiled accepted; found 2026-11-28, temp-5, review of plan-placeholder-reads.md step 1's stage (b); reproduced on binate main `cc76b7a07`; pre-existing)

With `interface I[T any] { m() (T, T) }`, `type G[T any] struct { a [len(pick(func() int { var i @I[[1 << 62]T];
_ = i; return 0 }))]int; t T }`, `func mk[T any]() G[T] { var g G[T]; return g }` and `var V = mk[uint8]()`, the
program compiles.  With `var V G[uint8]` (G[uint8] built directly), or G[uint8] built in a function body, it is
"the results are too large together" for I[[1 << 62]uint8]'s m, as it should be.  Here G[uint8] is first built
while mk[uint8]'s signature is derived for V's head (Generics.DerivingInstanceSig), so the instantiations the
literal forms are not user-facing (instantiateGenericDeclWithArgs): resolveIfaceInstanceMethods and
requireInstantiatedIfaceMethodsSized never size I[[1 << 62]uint8]'s methods, and no later check of the instance
does.  The literal is code the program writes: what it forms is a use wherever the instance holding it was first
built.  Constraint misses in it are reported, and so are the instance's own errors; only the sizing is lost.  Fix:
judge what such a literal forms as a use -- e.g. the check of a `len` operand of a build made in a derivation runs
with DerivingInstanceSig cleared (check_len_head_build.bn sets it again for that check), or the interface
instances it names are sized when that check is made -- with conformance tests of the program above and of the
direct build.

### Does populateInstantiatedInterface's speculative (`userFacing` false) path still have a valid-program case? — 🔴 OPEN (cleanup question; found 2026-10-16, work-5, review of the generic-type method-signature sizing)

The split exists so an impl-match probe that instantiates an interface (`Consumer[Wrap[Op]]` probing `Wrap[Op]`'s
impl `Sink[K]`) does not report Sink[Op]'s by-value method on valid code.  Now that a generic type's instance
methods are sized, a `Wrap[Op]` whose impl names `Sink[Op]` with a by-value `Op` method has the same method itself
and is rejected, so the scenario TestSpeculativeIfaceInstNoOpaqueByValueLeak was written for no longer has a valid
form.  Find whether any valid program still reaches the speculative path with a method the user-facing check
would reject; if none, the split (and requireInstantiatedIfaceMethodsSized's re-check) can go.

### A member read is a cycle when another member of its type depends on the reader — the checker judges it per type, not per member — 🔴 NEEDS DECISION (found 2026-10-27, work-7, review of the member-read fix; pre-existing, before binate `f7e99b80b` as "cannot access field on this type")

`type X struct { b [len(p.c)]uint8 }`, `var p *Z`, `type Z struct { c [16]uint8; d [sizeof(X)]uint8 }` is "cyclic
type definition involving `X`": reading `p.c` collects Z, whose `d` reads X's size while X is collected.  `c` does
not depend on X, so resolving members one at a time would accept it; with `var p Z` (Z by value) main reports the
same cycle.  Interfaces likewise: `type X struct { b [len(i1.m())]uint8 }`, `var i1 *I1`, `var i2 *I2`,
`interface I1 { m() [len(i2.n())]uint8; k() [3]uint8 }`, `interface I2 { n() [len(i1.k())]uint8 }` is "cyclic type
definition involving `I1`": I1's methods are added together, and `k` is read while `m` is resolved.  The spec's
`type.named.value-acyclic` covers a type containing itself by value, not a layout reached through an array length,
so whether these programs are valid is not decided.  Decide: such cycles judged per type (say so in the spec, with
a conformance error test), or per member (a struct's fields and an interface's methods resolved one at a time on
demand, with tests).

A pointer's target is read the same way (found 2026-12-07, work-1, review of the walked-type layout wait): `type P
struct { b *Box[R]; q *([sizeof(Box[R])]int8) }`, with `type R struct { p P }` and `type Box[X any] struct { pad
[sizeof(X)]uint8 }`, is a cycle; so is `type R struct { f *([len(mk[R]())]int8) }` with `func mk[T any]()
[sizeof(T)]int8` -- R's layout needs only that f is a pointer, but f's type needs its length.  With Box[R] in a field
beside a function-value form, the checker panics (the MAJOR entry "The checker panics on a field's function-value
type whose result's length calls a generic function's instance").

### A generic alias of a struct type that takes the size of a type being collected is a false cycle — 🔴 OPEN, waits on a decision (back-burnered 2026-12-07, work-7 self-drive) (a valid program rejected; found 2026-10-28, work-7, review of the abstract-declaration wait; reproduced on main; pre-existing)

`type A[T any] = struct { a [sizeof(N)]uint8; t T }` with `type N struct { v int64; w int64; p *A[int] }` is
"cyclic type definition involving `N`", though N holds A[int] only through a pointer; N's field then keeps the
struct with `[0]uint8` (`n.p = &x`, x an A[int], is "cannot assign *struct { a [24]uint8; t int } to *struct { a
[0]uint8; t int }").  A generic alias's target is resolved for its arguments (instantiateGenericAlias) in no layout
frame that can wait, unlike a generic type's instance (check/check_layout_wait.bn).  Fix: let the alias target's
resolution wait as an instance's build does, and be resolved again once the layout is built, with a unit test.

A generic alias of an array type reading the size of a type being walked is the same (found 2026-12-07, work-1):
`type Al[X any] = [sizeof(R)]X`, with `var v [sizeof(R)]int`, `type R struct { p P }` and `type P struct { b
*Al[int] }`, is "cyclic type definition involving `R` (in Al[int] ...)"; a generic struct type in Al's place
compiles, its instance waiting for R's walk.

Back-burnered 2026-12-07 (work-7): this waits on the NEEDS DECISION entry "A member read is a cycle when another
member of its type depends on the reader", whose 2026-12-07 note ("A pointer's target is read the same way") is
this class.  An alias is its target (`type.alias.transparency`), so N's `p *A[int]` is `p *struct { a
[sizeof(N)]uint8; t int }`, and that inline form is "cyclic type definition involving `N`" too, as is a
non-generic alias of the struct ("invalid recursive type alias A"); only a generic struct type, a distinct
type whose instance's build waits, compiles.  If such programs are decided valid, the fix is to resolve a
pointee's array lengths once the layout they read is built -- inline, through an alias and through a generic
alias alike -- not to give the generic alias alone a layout frame.

### A member read of an imported generic's instance in progress is a cycle, where a local generic's waits — 🔴 OPEN (minor: a valid program rejected; found 2026-12-07, work-6, review of the batch's "a member an instance in progress will not get is undefined" change; pre-existing)

With lib's `.bni` declaring `type Box[U any] struct { a [sizeof(U)]uint8 }` and `func (b Box[U]) h(x int) [3]int`, a
main of `var bw lib.Box[X]`, `type X struct { b [K]uint8 }` and `const K = 16 + len(bw.h(0))` is "cyclic type
definition involving `Box`" at the `len`; with Box and h declared in main itself the read waits for Box[X]'s build and
the program prints 19.  h is public, so it is not the private-method case of the curPkgPath entries above (a method
private to another package's `.bn`); whether the cause is theirs (the foreign build's `curPkgPath`) is not traced.
Fix: to trace -- where the read of an imported instance's method gives up rather than waiting -- with a conformance
test of both forms.

### Inside an imported generic's build, a method of the package's own type not defined yet is "undefined": `len(mv.h(0))` read there fails — 🟡 IN PROGRESS (claimed 2026-12-07, temp-5, self-drive batch, with the fix of "A `len` head inside an imported generic is typed by the importing package's function"); was 🔴 OPEN (minor: a valid program rejected with a wrong diagnostic; found 2026-11-29, temp-5, review of the fix for a constant's method head inside an instance's build; reproduced on binate main `51ec64e9f`, with that fix and without it; pre-existing)

With a package `pkg/gq` declaring `type Box[U any] struct { a [sizeof(U)]uint8 }` and `func (b Box[U]) H(x int)
[3]int`, a main package declaring, in this order, `type N struct { v int64; p *gq.Box[X] }`, `type X struct { b
[K]uint8 }`, `type M struct { q int }`, `func (m M) h(x int) [3]int`, `var mv M` and `const K = 16 + len(mv.h(0))`
is "undefined: h" at the call.  With `p *X` it compiles (19), and so does the program with Box declared in main, or
with a function `hf` called in place of the method.  K is first resolved inside gq.Box[X]'s build, which sets
`c.curPkgPath` to pkg/gq (check_generic_populate.bn), and enterPackageDecl does not set it back for the constant
resolved on demand there; batchMethodOnDemand (check_decl_batch_method.bn) defines a method on demand only while
`curPkgPath` is the batch's package, so h is not found (likely, from reading those lines; not traced).  With
`len(mv.h(K))` it is "constant definition cycle involving `K`" as well.  The forms whose receiver is the instance
being built are an entry of their own ("A method of an imported generic's instance read inside that instance's own
build").  The note about `curPkgPath` at the end of "A deferred early read of a variable leaves the function
instances its check built cached" is the first case.  Fix: resolving one of the batch's declarations on demand
makes the batch's package current (enterPackageDecl, leavePackageDecl); a conformance test of each form, with the
package under the test.

### A method of an imported generic's instance read inside that instance's own build is a "cyclic type definition" — 🟡 IN PROGRESS (claimed 2026-12-07, temp-5, self-drive batch); was 🔴 OPEN (minor: a valid program rejected; found 2026-11-29, temp-5, review of the fix for a constant's method head inside an instance's build; split out 2026-12-07 from "Inside an imported generic's build, a method of the package's own type not defined yet is "undefined""; reproduced with a compiler built from binate main `a9ae8d2c6`; pre-existing)

With `pkg/q` declaring `type Box[U any] struct { a [sizeof(U)]uint8 }` and `func (b Box[U]) H(x int) [3]int`, a
main package declaring `var bw q.Box[X]`, `type X struct { b [K]uint8 }` and `const K = 16 + len(bw.H(0))` is
"cyclic type definition involving `Box`" at `H`, and with `len(bw.H(K))` "constant definition cycle involving
`K`"; with Box declared in main both compile (K is 19).  K is first read inside q.Box[X]'s build: its field's
`sizeof(X)` needs X, whose length is K, and the head of `len(bw.H(0))` needs the method H of the instance being
built.  populateInstantiatedType (check_generic_populate.bn) resolves an instance's fields before it copies the
generic's methods onto it (copyPlaceholderMethods), so the read finds no H, and memberMissingNotBuilt
(check_member_read.bn) reports the cycle when nothing can wait (waitForLayoutHere).  Why the generic declared in
main does not hit it is not traced.  A head needs only the method's signature, which does not depend on the
instance's fields, so the read could take H's signature from the generic's declaration with the type arguments
substituted, or the instance could be given its methods before its fields are resolved.  Tests: the forms above
(with and without a `type N struct { v int64; p *q.Box[X] }` declared first), as conformance tests with the
package under the test.

### A method `len` head on a variable whose own resolution builds its instance type takes the call's arguments as dependencies: `len(bw.H(K))` is a false constant cycle — 🔴 OPEN (minor: a valid program rejected; found 2026-12-07, temp-5, fixing "A method of an imported generic's instance read inside that instance's own build"; pre-existing: the same with a compiler built before that fix)

With `type Box[U any] struct { a [sizeof(U)]uint8 }` and `func (b Box[U]) H(x int) [3]int` -- declared in main,
before or after the rest, or imported as `q.Box` --, `var bw Box[X]`, `type X struct { b [K]uint8 }` and `const K =
16 + len(bw.H(K))` is "constant definition cycle involving `K`".  `len(bw.H(0))` compiles (K is 19), and so does
`H(K)` when the instance is first built for a pointer field declared before bw (`type N struct { v int64; p
*q.Box[X] }`), and in a `.bni` (`var BW q.Box[X]`, `const K = 16 + len(BW.H(K))`).  K is first resolved inside
bw's own type resolution -- the instance's field `sizeof(X)` needs X, whose length is K -- while bw's symbol still
holds its placeholder.  The by-name walk decides the head from the receiver's type (constMethodHead ->
methodHeadDecl, check_by_name_results.bn), finds no method on the placeholder, and so takes the constants the call's
arguments name as K's dependencies: K reads itself.  With `H(0)` that first resolution's length is left without a
value and redone once bw is typed.  A head needs only the method's result type, which the variable's declared type
gives without its layout.  Fix: decide the head of a method call on a variable being resolved from its declared type
expression -- a generic's method entries (genericMethodNamed), a named type's declaration -- not its placeholder;
then check what the constant's own check does with the call on the placeholder (calleeResult returns no head there,
and checking the call in full may read K too; not traced).  Tests: the forms above, as unit tests and a conformance
test (the main package's generic and an imported one).

### A bare constant-group member repeating a `len` head on a generic instance's method, first read inside that instance's build, panics IR-gen — 🟡 IN PROGRESS (claimed 2026-12-07, temp-5, self-drive batch); was 🔴 OPEN MAJOR (an internal compiler panic on a valid program; found 2026-12-07, temp-5, a review of the fix of "A method of an imported generic's instance read inside that instance's own build is a "cyclic type definition"" (not yet landed); pre-existing: every bnc built in temp-5 since 2026-12-06 (bnc-0.0.18-pre1) panics, while bnc-0.0.17 compiles it)

With `type Box[U any] struct { a [sizeof(U)]uint8 }` and `func (b Box[U]) H(x int) [3]int` declared in main, `var
bw Box[X]`, `type X struct { b [K2]uint8 }` and `const ( K = 16 + len(bw.H(0)); K2 )`, with `func main() {
fmt.Println(K2) }`, bnc panics: "internal error: IR-gen has no type for the checker's <error> (compiler bug)".  It
should print 19 (K = K2 = 19); bnc-0.0.17 prints it.  With Box imported as `q.Box` the program is rejected
("cyclic type definition involving `Box`") until that fix, which takes the head from the generic's method entry,
and panics the same way with it.  With X reading the explicit member K (`K = 16 + len(bw.H(0)) + iota` after `K0 =
iota`, K2 bare) it compiles (K is 20), and so does a non-generic receiver type (`type T struct { b [K2]uint8 }` with
a method H; 19).  So the bare member K2's repeated initializer, first read inside bw's instance build (the field's
`sizeof(X)` needs X, whose length is K2), is where it goes wrong -- probably K2 left with an error type and nothing
reported; not traced.  Tests: the forms above, as a conformance test (main's generic and an imported one) and a
check unit test that K2 is 19.

### An error in a generic method's result, read for a `len` head inside its instance's build, is reported without the instance — 🔴 OPEN (minor: a diagnostic that reads as the generic declaration's; found 2026-12-07, temp-5, a review of the fix of "A method of an imported generic's instance read inside that instance's own build is a "cyclic type definition"" (not yet landed); pre-existing for a generic declared in main)

With `type Box[U any, V any] struct { a [sizeof(U)]uint8 }` and `func (b Box[U, V]) H(x int) [sizeof(V) - 100]int`
declared in main, `var bw Box[X, int64]`, `type X struct { b [K]uint8 }` and `const K = 16 + len(bw.H(0))`, the
first error is "array length is too large" at H's result length, with no "(in Box[X, int64].H, instantiated at
…)"; the second, at the array in H's body, has it.  With Box imported as `q.Box` (and that fix) the first report is
in q's `.bni`, and reads as an error of pkg/q's generic.  The head resolves the method's result for the instance
(instanceMethodResult, check_var_head.bn, and the imported generic's counterpart from that fix) without naming the
instance, as copyGenericMethod does (pushInstanceNaming, check_instance_naming.bn).  Fix: name the instance there
too.  Tests: the forms above, the error naming `Box[X, int64].H`.

### A member an instance does not have, selected inside that instance's own build, is a "cyclic type definition", not "undefined" — 🟡 IN PROGRESS (claimed 2026-12-07, work-6, self-drive batch); was 🔴 OPEN (minor: a wrong diagnostic for an invalid program; found 2026-12-07, temp-5, fixing "A method of an imported generic's instance read inside that instance's own build"; pre-existing: the same with a compiler built before that fix)

With `type Box[U any] struct { a [sizeof(U)]uint8 }` (in main, or imported as `q.Box`), `var bw Box[X]`, `type X
struct { b [K]uint8 }` and `const K = 16 + len(bw.zz(0))`, where Box has no member zz, the error is "cyclic type
definition involving `Box`" at `zz`, and so for a method private to q's `.bn` (`func (b Box[U]) h(x int)
[3]int`) called from main as `bw.h(0)`; read where the instance is built already (`var bw q.Box[int]`, `const K =
len(bw.h(0))`), that is "undefined: h".  memberMissingNotBuilt (check_member_read.bn) takes any name missing on an
instance in progress for a member not built yet (memberNotBuilt: wait, or report the cycle); for an interface being
collected it does so only when the interface's declaration has the method (ifaceDeclHasMethod).  Fix: the same for
an instance -- only when its generic's declaration has a field of that name (fieldPath) or a method that may be
selected here (genericMethodNamed, privateGenericMethodPkg); otherwise the selector's own error.  Tests: the forms
above, for main's generic and an imported one.
The private method's form (`bw.h(0)` from main) stays a cycle until main's constant, resolved on demand inside
q.Box[X]'s build, is checked with main current: the `curPkgPath` part of "A `len` head inside an imported generic
is typed by the importing package's function of the same name" (claimed by temp-5).

### A method missing from a generic interface's instance that extends another, read inside its build, is a cycle, not "undefined" — 🔴 OPEN (minor: a wrong diagnostic for an invalid program; found 2026-12-07, work-6, the review of the instance-member change)

With `interface J { P() [3]int }`, `interface I[T any] : J { N(p *([sizeof(T)]uint8)) }`, `var iv *I[X]`, `type X
struct { b [K]uint8 }` and `const K = 16 + len(iv.Z())`, where neither I nor J declares Z, the error is "cyclic
type definition involving `I`" at Z; with I extending nothing it is "undefined: Z".  instanceGetsMember
(check_member_read.bn) takes a generic interface that extends another to get any name, not following its parents
(its declaration's Interfaces).  Fix: follow them -- a parent named in the batch or a `.bni`, through an
instantiation, an imported one by its interface -- and take one it cannot read to have the name.  Test:
TestMemberReadIfaceInstanceMember, with the case above.

### A deferred early read of a variable leaves the function instances its check built cached — 🔴 OPEN (minor: a misleading diagnostic; found 2026-10-19, work-5, review of the on-demand functions change; by reasoning)

`batchVarOnDemand` (check/check_decl_batch.bn), deferring a variable's check read while types are collected, drops
its errors but not the generic-function instances (`FuncInstance`s) or queued instance work the check built.
`type B [len(tbl)]uint8`, `var tbl = gf[int]()`, then `func gf[T any]() [<a length negative for T=int>]T`: the
instance's signature error defers the check and is dropped; `recheckDeferredVars` then hits the cached instance and
reports a misleading "declare its type" at tbl, while the real error surfaces only from the instance's body check.
The program is rejected either way.  The REPL undoes such caches (`markInstCaches` / `dropInstCaches`,
`discardInstWork`), but dropping them mid-collection could leave a function defined on demand meanwhile with a
signature naming a dropped instance type, so the fix needs care.  Also noted by that review, with no concrete case:
a lookup made from an imported generic's instance-signature scope (which sets `c.curPkgPath` to the generic's home)
could define a same-named local function on demand, and `enterPackageDecl` does not reset `curPkgPath`.

### asm object writers: narrow index fields bind the wrong symbol or section past their range, with no error — 🟡 IN PROGRESS (claimed 2026-12-07, temp-5, self-drive batch); was 🔴 OPEN (minor: needs over 16M symbols or about 65,000 sections; found 2026-10-31, work-1, review of the 4 GiB checks; pre-existing; by reading)

- A relocation's symbol index is 24 bits in ELF32 (r_info, `ri32 << 8` in elf.bn) and in Mach-O (r_symbolnum,
  `& 0x00FFFFFF` in macho_reloc.bn and macho_pair.bn): past 2^24 symbols it names another symbol.
- ELF's section count and indices are 16 bits (e_shnum in elf.bn, st_shndx in elf_symtab.bn): from 0xFF00 the
  indices are reserved (SHN_LORESERVE), and the gABI's escape (SHN_XINDEX, an SHT_SYMTAB_SHNDX section, the
  real count in section 0's sh_size) is not written; nothing caps the count.  The Mach-O writer does check its
  255-section limit (macho_sect.bn).
Fix: an error past each field's range, or (ELF sections) the SHN_XINDEX encoding, as clang writes it.

### bnld's ELF reader does not read extended section numbering: an object of 0xFF00 or more sections is "object has no section headers" — 🟡 IN PROGRESS (claimed 2026-12-07, temp-5, self-drive batch); was 🔴 OPEN (minor: a valid object rejected with a wrong diagnostic; found 2026-12-07, temp-5, reading the reader for the asm writers' narrow index fields; by reading)

From SHN_LORESERVE (0xFF00) section headers, an ELF object's e_shnum is 0 and section header 0's sh_size holds the
count; a symbol in a section at index 0xFF00 or past has st_shndx SHN_XINDEX (0xFFFF), its index in the
SHT_SYMTAB_SHNDX section (a 32-bit word per symbol); and an e_shstrndx of SHN_XINDEX is in section header 0's
sh_link.  clang writes them (`clang -c` of a file with 65,300 `.section` directives), and so does bnas once the
writer's narrow-index entry is fixed.  bnld reads none of them: parseObjectBytes (link/parse_elf.bn) takes e_shnum
as the count and rejects 0 as "object has no section headers"; parseSymbols takes an st_shndx of SHN_XINDEX, which
is past the count, as undefined (`shndx >= shnum`), which would bind the symbol to another definition or leave it
unresolved; readDynSymbolNames (libsearch.bn) reads a shared object's e_shnum alone (0: "has no .dynsym").  Fix:
read the count from section header 0 when e_shnum is 0 (and the string table index from its sh_link when
e_shstrndx is SHN_XINDEX), and an SHN_XINDEX symbol's index from the SHT_SYMTAB_SHNDX section that links to the
symbol table; reject an SHN_XINDEX with no such section.  Tests: a unit test reading an object of 0xFEFF
sections written by asm/elf, and a link of one.

### asm Mach-O writer: init / fini / preinit arrays are rejected — map them to `__mod_init_func` / `__mod_term_func`? — 🔴 NEEDS DECISION (found 2026-10-15, work-2, review of the section-flags change)

The Mach-O writer (`machoSectionsOk`, pkg/binate/asm/macho/macho_sect.bn) rejects a section named
init_array / fini_array / preinit_array (alone or with a "." suffix): written as an ordinary `__DATA` section,
as it was before, its functions would silently never run.  The Mach-O equivalent of an init array is
`__DATA,__mod_init_func` (S_MOD_INIT_FUNC_POINTERS), of a fini array `__mod_term_func`
(S_MOD_TERM_FUNC_POINTERS); preinit arrays and priority suffixes (`init_array.N`) have none.  Decide: map
init_array / fini_array to them (and keep rejecting preinit and suffixed arrays), or keep rejecting.  Also
open: note sections (note*) — SHT_NOTE on ELF — are ordinary sections on Mach-O, which has no notes.

### Thread-local storage in the assembler and bnld (the TLS series) — 🟡 IN PROGRESS (claimed 2026-10-17, work-2; stages 4–7 in work-2's 2026-12-07 self-drive batch (user: "roll it in with another self-drive batch (of 10 total?)"); user: "let's continue with the items on the list"; scope user 2026-10-09: "All, staged"; 2026-10-17: "All three arches (Recommended)")

Nothing handles TLS today: the assembler rejects `.tdata` / `.tbss`, `%tls_object` and every TLS operator;
bnld reads `.tdata` / `.tbss` as plain data / bss and rejects every TLS relocation, so no C object using
`__thread` links with bnld on any target.  Stages (all three arches: aa64, x86-64, arm32, ELF and
Mach-O) and the clang survey are in `plan-tls.md`.  Progress: stage 1, the assembler's thread-local sections
and symbols — landed binate `08e9b84b1` (2026-10-17); bnld rejects thread-local storage in an input (an SHF_TLS
section or STT_TLS symbol, a Mach-O S_THREAD_LOCAL_* section) until it links it — landed binate `4d91dc223`
(2026-10-17); stage 2a, the aa64 local-exec / local-dynamic operators (`:tprel_*:`, `:dtprel_*:`) — landed
binate `54d587043` (2026-10-17); 2b, initial-exec / TLSDESC (`:gottprel*:`, `:tlsdesc*:`, `.tlsdesccall`,
`:tlsdesc_auth*:`) — landed binate `7df7a13b2` (2026-10-18); 2c, Mach-O `@TLVPPAGE` / `@TLVPPAGEOFF` — landed binate
`0b78c67a8` (2026-10-18; a TLV program assembled here links with ld64 and runs).  Stage 2 is complete.  Stage 3,
the x86-64 operators: 3a, a memory operand's `@TPOFF` / `@DTPOFF`, segment overrides and prefix instructions — landed
binate `ed7d60e28` (2026-11-09); 3b, CALL / JMP through memory, `@tlscall` and thread-local data — `d7a1706fc`
(2026-11-09; an alias-addend fix it surfaced, `007aabfb8`); 3c, Mach-O `@TLVP` — `858380bd5` (2026-11-10, after the
SSE encoders moved to `asm/x64/sse`, `f01e251f3`); 3d1, a symbol as an immediate (`offset x`, `offset x@TPOFF`) and
`movabs` — `1685462f9` (2026-11-10); 3d2, a symbol in a memory operand, the displacement before the brackets and
`rip` anywhere — `ab5e933e5` (2026-11-11).  Stage 3 is complete.  Next (user, 2026-10-18): the x86-64 parser
coverage entry (bnas section), then stage 4, the arm32 operators.

### bnld: the firmware-arm and script-arm drivers do not place arm32's unwind index — 🔴 NEEDS DECISION (found 2026-10-16, work-2, the `.ARM.exidx` change)

The baremetal-arm driver places `.ARM.exidx` (PlaceArmExidx) and `.ARM.extab`; drivers/firmware-arm.bn and
drivers/script-arm.bn place neither, so a clang-compiled C object's index is left unplaced and dropped
without a word (the builder fails only for an unplaced init / fini array, or an `.eh_frame` its search table
counts).  An unwinder that looks the table up by `__exidx_start` / `__exidx_end` fails the link as undefined
(only PlaceArmExidx defines them); one that never runs is unaffected.  Options: (a) add PlaceArmExidx and
`*(.ARM.extab*)` to both drivers, after their code, as baremetal-arm does; (b) also make the builder reject
an unplaced index, as it rejects an unplaced array, with an explicit way for a driver to discard one; (c)
leave the two drivers minimal.  Recommendation: (a) and (b), so no driver loses the index without saying so.

### bnld Mach-O: unwind info is dropped — `__compact_unwind` / `__eh_frame` read and discarded, no `__unwind_info` written — 🔴 OPEN (found 2026-10-16, work-2, the ELF unwind-tables work)

bnld's Mach-O reader drops clang's `__LD,__compact_unwind` and `__TEXT,__eh_frame` (parse_macho.bn), and the
writers emit no `__TEXT,__unwind_info` — the two-level lookup table ld64 builds from the compact-unwind
entries, with `__eh_frame` for frames compact unwind cannot describe, and which libunwind finds through that
section — so a bnld-linked Mach-O program cannot unwind through its C code (C++ exceptions, `backtrace()`):
the Mach-O counterpart of the ELF gap closed by binate `10adaecd2`.  Do: read `__compact_unwind` (with its
section-relative relocations; see "bnld's Mach-O reader has no general section-relative (non-extern) reloc
support") and `__eh_frame`, write `__unwind_info` as ld64 does, and add an e2e that unwinds through
bnld-linked C code on macOS.

### asm: unwind directives are rejected — `.cfi_*`, and arm32's EHABI `.fnstart` / `.fnend` / `.cantunwind` / … — 🔴 OPEN (found 2026-10-16, work-2, the bnld `.ARM.exidx` change)

The text assembler knows no unwind directive ("unknown directive"), so hand-written assembly (bnas input,
the runtime `.s` files) cannot describe its frames.  clang turns `.cfi_startproc` … `.cfi_endproc` and the
CFA rules between them (`.cfi_def_cfa*`, `.cfi_offset`, `.cfi_restore`, `.cfi_remember_state`, …) into
`.eh_frame` FDEs on ELF and compact-unwind entries on Mach-O, and arm32's EHABI directives (`.fnstart` /
`.fnend` / `.cantunwind` / `.save` / `.vsave` / `.setfp` / `.pad` / `.movsp` / `.personality` /
`.personalityindex` / `.handlerdata` / `.unwind_raw`) into `.ARM.exidx` / `.ARM.extab` entries.  In scope
as assembler completeness (every directive clang accepts), each target's output verified against clang's
objects; bnld already links the ELF forms.

### Neither backend probes the stack for a large frame — a frame past the guard page can step over it — 🔴 OPEN MAJOR (found 2026-10-18, work-1, review of the native aa64 16 MiB fix; pre-existing; needs a decision)

A function's prologue moves SP down by its whole frame in one step (native: `sub sp, sp, #frame`, now also past 16
MiB on aarch64; LLVM: the IR carries no "probe-stack" attribute, so clang emits none either), so with the stack
nearly exhausted a frame larger than the guard region sets SP past the guard page, into whatever is mapped below
(another thread's stack, the heap), and the function's stores corrupt it instead of faulting (the "stack clash"
class).  clang probes such frames on its own targets (macOS: `___chkstk_darwin`; Linux: `-fstack-clash-protection`).
Fix: probe each guard-sized step of a large frame in the native prologues (touch every page, or a probe loop),
give the LLVM backend's functions the matching "probe-stack" attribute, and decide the bare-metal behaviour (no
guard page there).  Test: a recursion with a frame past the guard size that overflows must fault, not corrupt.

### No CI lane runs the LLVM arm32 bare-metal mode at -O2 — 🔴 OPEN (raised 2026-09-30, work-1; awaiting a user decision)

.github/workflows/conformance-o2.yml runs builder-comp (host LLVM) and the native modes at -O2, not
builder-comp_arm32_baremetal, so bare-metal -O2 link failures (`__aeabi_memclr`, fixed in `457365120`) went
unnoticed.  Locally that mode now passes the 805-test call/aggregate subset at -O2 (1414/0); the one known -O2
failure is stdlib/debug/001_callers (see "stdlib/debug/001_callers prints "short" at -O2 …"), which needs its own
decision before a lane can go green (xfail markers are per mode, not per -O level).  Adding the lane is the user's
call (CI wiring).

### The conformance runner has no compile-size / compile-memory guard — one pathological test can exhaust the machine — 🔴 OPEN (split out of the 1301 whole-array-load entry, 2026-09-28, work-1; user: "yes, keep the 1301 suggestion as its own todo")

Conformance 1301 used to make clang -cc1 pass 4.5 GB RSS, and an unwatched `builder-comp-comp` run on
2026-09-28 drove the machine into memory-pressure jetsam, while the test itself "passed" — nothing flagged
the blow-up.  1301 is fixed (binate `e0287aa7b`), but any future test (or compiler regression) with the
same shape would do it again: the per-leaf aggregate lowering entry below is one live source.  Proposal:
make the runner fail a test whose compile (bnc and its clang/linker children) exceeds a memory or time
budget, instead of letting it take the machine down.  macOS has no working `ulimit -v`, so this needs a
watcher on the process tree's RSS (the ad hoc local one sampled `ps` every 2 s and killed any descendant
over 4 GB) or a per-test timeout plus a post-hoc peak-RSS check (`/usr/bin/time -l` reports the max over
waited-for children).  Wiring it into CI is a separate decision.

### A managed operand borrowed during evaluation can be freed by a later operand's side effect — spec it as undefined behavior; consider a bnlint check — 🔴 OPEN (found 2026-09-29, work-1, review of the evaluation-order change; pre-existing)

IR-gen reads a managed value from a variable as a BORROW (no RefInc) while it evaluates later operands; if a
later operand runs code that reassigns the variable holding the only reference, the pending use reads or
writes freed memory.  Repros (exit 139 under `DYLD_INSERT_LIBRARIES=/usr/lib/libgmalloc.dylib`), all on the
compiler before the evaluation-order change: `f(s, g())` with `g` reassigning global `s @[]int` (f reads a
freed slice); `s[g()] = 5` and a read of `s[g()]`; parallel `p, p.val = q, 5` (p a sole-owner @Node).  The
base-before-index change extends it to `s[g()]++`, `&s[g()]`, `ps[h()].x = 3`, and a field/element address
through a managed pointer (`p.arr[g()]`).  Not `mem.raw-uaf` (no raw value in user code: the compiler chose
the borrow).  Decided (user, 2026-09-29): NOT a compiler fix — a hidden RefInc/RefDec is rejected ("That's a
hidden refinc/refdec, which we don't like"), and holding a reference whenever a later operand has a call is
needlessly expensive when the call doesn't touch the earlier value.  The spec makes it undefined behavior
(docs `e2c178c`: §18.7 `mem.operand-release`, listed in §21.6).  Remaining here:
a possible bnlint rule — e.g. flag an expression/statement that reads a managed GLOBAL (or a field/element of
one) as an operand before a later operand that contains a call (any call can reassign a global).

### The LLVM backend lowers aggregate loads, copies and zero-fills one scalar leaf at a time — IR (and clang memory) grows with array length — 🟡 IN PROGRESS (found 2026-09-28, work-1, while fixing conformance 1301's whole-array load; pre-existing; claimed 2026-09-29, work-1; zero-fill + memory-to-memory copy DONE `a39d67d9f`; memory-backed values step 1 (bulk load stored as a whole) DONE `575fb43ee`; by-value arguments DONE `c97493379`; returns + sret call results DONE `352691b60` — the 100 KB pass/return program is 475 lines of IR, 0.2 s; extracts DONE `18ffbb48c`)

Every aggregate memory operation in the LLVM backend decomposes per scalar leaf: a zero-fill is one GEP +
`store 0` per leaf (codegen emit_copy.bn `emitFieldwiseZero` / `emitZeroRec`), a copy one GEP + load +
store per leaf (`emitCopyRec`), an aggregate load one load + `insertvalue` per leaf
(emit_copy_ssa_load.bn).  So the emitted IR is O(number of array elements):
- `var buf [1000000]uint8` in a function: 1,000,000 `store i8 0` (2M lines of IR);
- `var d [100000]uint8 = src` (a global): 800k lines (per-byte zero-fill, then per-byte load +
  insertvalue);
- conformance 1301's `var local [2]Big` (`Big` holds `[70001]uint8`): 140,002 byte stores, most of its
  remaining 13 MB of IR.
A local array of a few MB drives clang into multi-GB RSS, which is the same failure 1301 had.  Native aa64
compiles the 1 MB case in 0.07 s, so this is LLVM-specific.
Why it is per-leaf: emitFieldwiseZero's doc says an aggregate `store zeroinitializer` may lower to
`memset` / `__aeabi_memclr`, which bare metal does not carry.  But `runtime/baremetal_arm32/semihost.s`
already provides byte-loop `memset` / `memcpy` / `memmove` / `memcmp` for exactly the calls clang emits
implicitly (not `__aeabi_memclr`), so that rationale needs re-checking per target.
Fix direction (needs a decision): emit a loop over the elements for an array past a small size (it would
need `"no-builtins"` so LLVM does not turn it back into memset, if memset is to be avoided), or allow the
memset/memcpy intrinsics and provide every symbol they can lower to on each target.
No test pins it yet: unit-test xfails are per package and mode (scripts/unittest/), so one codegen test
can't be marked expected-fail, and a conformance test big enough to show it would exhaust memory until
the fix lands.
Recon (2026-09-29, work-1): the per-leaf lowering is deliberate — done/plan-codegen-c-free-copies.md (shipped
2026-06-01) made bnc-emitted code free of memcpy / memset / memmove / `__aeabi_*` so bare metal (no libc, and
semihost.s has no `__aeabi_*`) links; that plan already named the follow-up for big aggregates: "a
Binate-level byte-loop helper (`rt.CopyBytes(dst, src, n)`) ... add later if measured" — now measured.  Also
found: on HOSTED targets at `-O2` LLVM's loop idioms already turn a plain Binate copy loop into a libc
`memcpy` call (`nm -u` shows `_memcpy`) — only bare metal passes `-ffreestanding` (cmd/bnc/target.bn), which
stops that; so the C-free property holds for bnc-emitted aggregate ops but not for optimized user loops on
hosted targets (a separate question).  Options: (A) above a size / leaf-count threshold, emit a call to a
C-free runtime helper (rt.ZeroBytes / rt.CopyBytes — Binate, later per-arch asm) for zero-fill and
memory-to-memory copy — O(1) IR on every target, keeps the C-free rule; (B) emit an IR loop over the
elements — O(1) IR, stays a loop on bare metal, but becomes libc memset/memcpy at hosted -O2; (C) allow the
llvm.memset/memcpy intrinsics — contradicts the C-free plan, needs `__aeabi_*` on bare metal.  Hard part in
any option: an aggregate LOAD is an SSA value (per-leaf load + insertvalue); a big one has to stay in memory
(temp + copy helper, the value represented by its address, as native does) — every SSA-aggregate consumer
(store, byval call arg, return, extract, phi) must accept that form.
Decided (user, 2026-09-29): "(A) is already our standard, and we already have rt.MemZero/rt.MemCopy (or
however they're spelled) ... and they mostly have per-arch assembly.  When running on Linux or Mac OS, we
can live with a call to memcpy; that's ok, given that stdlib isn't C free at all." — so big aggregates call
the existing runtime helpers; the hosted -O2 memcpy is accepted.
Stage 1 landed (binate `a39d67d9f`): above 16 scalar leaves emitFieldwiseZero / emitFieldwiseCopy call
rt.MemZero / rt.MemCopy — 1301 is 37 KB of IR (was 13 MB), a 1 MB local zero-fill 412 lines.  REMAINING:
large aggregate SSA values.  Measured with stage 1: a 100 KB array passed by value and returned by value
is 900k lines of IR, 382 s and 3.8 GB to compile.  Decided (user, 2026-09-29: "Doesn't (a) still leave the
'uncommon' case still rather disastrous?"): the full fix — every large-aggregate VALUE is memory-backed in
the LLVM backend (as native does): a load MemCopies into a function-scoped temp and the value is its
address; stores MemCopy from it, extracts GEP into it, by-value args / returns / call results / phis use
the address — every codegen producer and consumer of aggregate values handles that form.

Also (found 2026-10-18, work-1, review of int64 layout stage 3): a multi-return tuple with a bulk member is still
built as an SSA value, leaf by leaf — `func two(p *Big) (Big, int) { return *p, 3 }` emits 8202 per-leaf lines
for a 4 KB `Big`; for a `Big` past 2^31 bytes (a 64-bit target) int64 layout stage 3 (`651ea270e`) made it the
internal error "an aggregate too large for i32 offsets is emitted leaf by leaf" (before: a hang / out of memory).  The
tuple build needs the memory-backed form too.  So does `box(*p)` (OP_BOX stores an SSA value): a 4 KB struct boxes
in 12.6k lines of IR (4097 insertvalues), and a 3 GB one gets the same internal error.

### Per-instantiation checking (design B) follow-ups — 🔴 NEEDS DECISION (raised 2026-09-30 – 2026-10-02, work-4; design B itself is done, commits 1–7 landed)
- bnlint (CheckPackageDecls) skips the instance checks of a dependency's generics, whose bodies it does not
  check (bnc and bni check them: an interface-only package's `.bni` is its merged file).
- An instance whose constraint check failed is still checked (possible cascades of errors).
- Every instance error is reported as a user error (no ICE classification of a divergence between the
  abstract check and an instance's).
Plan (done): `done/plan-generic-instance-check.md`.

### Language feature: array-literal keys that depend on a type parameter — 🔴 OPEN (raised 2026-09-28, work-4)
`[sizeof(T)]uint8{sizeof(T) - 1: 7}` (a key whose value depends on a type parameter) is rejected today
(check_expr_composite.bn, "must be a constant").  User (2026-09-28): "they seem like they could be useful
(precisely for your example), but maybe not worth the effort of doing now. (OTOH, if it's easy to do now,
I guess we can allow.)"  Not easy before per-instantiation checking (design B) lands: IR-gen would need
each instantiation's key values.  After it, likely small: the abstract check defers a dependent key (as it
defers the element count), each instance's check validates it on its clone (KeyVal / KeyKnown), and
IR-gen reads the clone's stamps.  Needs a spec line (§7 composite literals) with it.

### Spec gap: which scope do for-header, range and type-switch binder names live in? — 🔴 OPEN (found 2026-09-28, work-4, review of the local-const redeclaration error)
The checker puts a `for` header's variables and `for … in` range variables in the same scope as the loop
body (`checkForStmt` pushes one scope), and a type-switch binder in each clause's scope, so `for i := 0; …
{ var i int }` / `{ const i = 1 }`, `for i, v in xs { const v = 1 }` and `switch v := x.(type) { case …:
const v = 1 }` are redeclaration errors (decl.var.redeclare / decl.const.redeclare).  The spec does not say
so: §9.5 `decl.scope.block` ("the bodies of … `for` … are blocks") reads as if the body were nested inside
the header's scope, where these would shadow.  Decide and state where these names live (and that a `:=` is
an "earlier declaration" for the redeclaration rules).

### Language feature: exempt a branch whose condition is constant-false for an instantiation from that instantiation's check — 🔴 OPEN (raised 2026-09-28, work-4, review of the gen.mono.check rule)
Under per-instantiation checking (spec §12.3 `gen.mono.check`, docs `9c9b08e`) both branches
of `if sizeof(T) == 4 { … bit_cast(uint32, t) … } else { … bit_cast(uint64, t) … }` are checked for every
T, so one always fails; Binate has no compile-time `if`.  The user accepted the limitation for now (my
recommendation: limitation + this todo).  Open questions if pursued: which conditions count as constant
for an instantiation, `&&` / `||`, `switch`, and whether the skipped branch is still checked abstractly.

### Resolve every package-level declaration on demand (a full demand-driven resolver) — 🔴 OPEN (raised 2026-09-29, work-4, review of the package-constant fix; user chose to track it: "go with your rec")

The package-constant fix resolves constants after collection and, on first read, the constants, types (for a
layout) and variables a read needs.  One path stays partial: an inferred-type variable named while types are
collected — by an array length, directly or through a constant it reads (`type B [len(tbl)]uint8; var tbl =
mk()`) — is checked against a half-collected package, so a function, type, method or impl declared later is
not there yet; the check reports that name as "declared later than a type whose array length needs it"
rather than resolving it.  Functions (binate `f1645f4c1`) and methods (binate `7206c4652`) are now defined on
demand; an impl declared later still is not (`var tbl = pick(&s)` before `impl S : I` gets "declare its type";
check_decl_batch_test.bn `TestArrayLenOfInferredVarNeedsLaterDecl` pins it).  Fix: resolve every package-level declaration on demand — function signatures,
types (for any use that needs their layout or methods), methods and impls — with one cycle stack, so the
order of collection never matters.  Needs conformance tests for each of those forms and for cycles through
them (`var v = F(); func F() [len(v)]int`, `type T [len(v)]int; var v = T{}`).
The `.bni` scope build (buildScopeFromFile) has the same gap for NAMED TYPES: constants and variables are
defined on demand (defineBniVarByName, work-3's `.bni` len fix), but a named type is resolved in declaration
order, so (found 2026-10-03 by the review of that fix; valid code rejected, each rejected before it too)
`const L = len(V); var V Buf; type Buf [4]int` → "not a constant expression"; `var V [S]int; type Size int;
const S Size = 4` → "array length must be a constant integer" (S records NOT_CONST); `var V [S]uint8; type H
struct{a int; b int}; const S = sizeof(H)` → S silently POISONED and V `[0]uint8` (only the package's own
checkBniVarMatch then complains).
Nor does a named type's array length define the `.bni` names it reads first (found 2026-10-26, work-5, probing
the `len(nosuch)` change; reproduced): `type T [N]int` before `const N = 3` in `q.bni`, or `type T [len(V)]int`
before `var V [3]int`, is "array length must be a constant integer" at q.bni, though the same in a `.bn`
compiles (a `.bn` constant or variable is resolved on demand): buildScopeFromFile's pass 2 resolves T, and so
evaluates its length, before it reaches N.

### aa64 text assembler: clang-valid instruction families still rejected (completeness) — 🟡 IN PROGRESS (listed 2026-09-26; claimed 2026-09-27, work-2/session; x64's `$` operands and a rejected line's bytes in work-2's 2026-12-07 self-drive batch (user: "roll it in with another self-drive batch (of 10 total?)"); user: "Next, after this lands", then "yes"; landing family by family)

Loud rejections, not mis-assembly, but the assembler is meant to be comprehensive: exclusive / acquire-
release loads and stores (LDXR/STXR/LDAXR/STLXR/LDXP/STXP/LDAR/STLR/LDAPR/LDLAR/LDAPUR/STLUR), LSE
atomics (LDADD*/STADD/SWP/CAS/CASP), LDTR/STTR*, LDRAA/LDRAB, NEON LD1/ST1/LD1R and NEON / FP arithmetic
text forms, CRC32*, PACGA/XPACI, CFINV/RMIF/SETF8, TLBI/AT, the `:abs_g*:` and TLS relocation
operators (with them, thread-local sections: `asm.SetSection` rejects the names tdata / tbss, which clang makes
SHF_TLS, until a section flag can mark one thread-local — ELF SHF_TLS, Mach-O `__thread_data` /
`__thread_bss` with the thread-local section types), `.L` / numeric local labels, literal pools (`ldr =imm`, deliberately rejected today); and `name = expr` constants, which are defined but can't be
referenced (lookupConst has no callers) — these four 🟡 IN PROGRESS (claimed 2026-09-30, work-2/session;
user: "yes"; plan and open decisions in `plan-aa64-asm-symbols.md`).  Each family: isa encoder (if missing) +
parser + golden lines from clang.

**Progress (work-2):** family by family, one reviewed commit each.  (1) exclusive / ordered loads and
stores — LDXR…STLXP, LDAR/STLR, LDLAR/STLLR, LDAPR, LDAPUR/STLUR incl. the RCPC3 SIMD&FP forms — landed
`920be83aa` (2026-09-27; LDXP/LDAXP Rt == Rt2 deliberately rejected, unlike clang).  (2) the rest of FEAT_LRCPC3's loads/stores — LDIAPP / STILP,
LDAPR post-index, STLR pre-index — landed `898eb3d59` (2026-09-27; the CONSTRAINED UNPREDICTABLE register
overlaps deliberately rejected, unlike clang).  (3) LSE atomics
(v8.1: LD<op>/ST<op>, SWP, CAS, CASP) — landed `69116ea9c` (2026-09-27).  (4) LDTR/STTR family and LDRAA/LDRAB
(incl. the bare `[Xn]!` pre-index) — landed `ac4c5fc69` (2026-09-27).  (5) CRC32 / CRC32C, the pointer-auth
register forms (PAC* / AUT* / XPAC* / PACGA) and flag manipulation (CFINV / XAFLAG / AXFLAG / RMIF /
SETF8 / SETF16) — landed `8114782c0` (2026-09-27).  (6) FP and Advanced SIMD, incl. the SIMD loads /
stores (LD1–LD4 / ST1–ST4, LD1R–LD4R, LDAP1 / STL1) and crypto — complete, last piece landed `ef7ab6191`
(2026-09-29); step-by-step record in `done/plan-aa64-asm-fp-simd.md`.  (7) the system operation tables —
TLBI / AT, all of DC / IC, DSB nXS, PRFM's SLC target, CLRBHB / PACM, every PSTATE field — landed `19e49d3c0`
(2026-09-30; a DSB immediate past 15 written as an expression deliberately rejected, since clang reads it by
its leading literal alone — user: "The reject sounds good").  (8) `.`-leading names, numeric local labels and
per-format temporary labels (plan item 3a) — landed `477048003` (2026-09-30).  (9) `name = expr` constants (plan
item 3b) — complete: numeric constants `1a31e768f`, symbol-valued expressions (multi-term addends, aliases,
`C = .`) `f9acb7bb6`, x64 label addends `331b13ee4`, constants in the symbol table `63c3ba948`, global / weak
numbers `bf00c139e`, global / weak aliases `da8befa0a` (2026-10-02).  (10) literal pools (plan item 3c) —
`ldr Wt|Xt, =expr`, `.ltorg` / `.pool` — landed `14b65cb8b` (2026-10-03; the 4-byte absolute data word a W entry
needs, `2a26ec4d9`).  (11) the MOVW-group relocation operators (plan item 3d, first part) —
`:abs_g*:` / `:prel_g*:` on MOVZ / MOVN / MOVK and `mov`, with bnld — landed `7010879cb` (2026-10-04).  (12)
`:pg_hi21_nc:` on ADRP, with bnld — landed `42f0697f2` (2026-10-04).  (13) the GOT forms (assembler):
`:gotpage_lo15:`, `:got:` literal loads, 8-byte GOT stores — landed `f38f50223` (2026-10-04).  (14)
bnld's linker-made GOT (all four drivers) — landed `c645a568e` (2026-10-05).  (15) a number after an absolute
MOVW operator folded as clang does (plan remaining (1)) — landed `6da46c766` (2026-10-14).  (16) bnld's MOVW
PREL `_NC` / PREL_G3 opcodes as lld (plan remaining (2)) — landed `fc29977b9` (2026-10-14).  (17) ELF
relocations against named locals made against the section symbol, as clang's (plan remaining (4)) — landed
`fbb62a67a` (2026-10-15); plan remaining (3), GOT addends on ELF, dropped (user 2026-10-14: keep rejecting).
Apple's legacy NEON syntax
(`dup.4s v0, w1`, `tbl.16b v0, {v1}, v3`), which clang
accepts on every target, is not supported (user, 2026-09-28: "we don't need alternate syntax, unless there's
a compelling reason (we've always tended to favor Intel/ARM syntax, I suppose)") — listed with the deliberate
rejects, `bf5f7966b`.  **Also in scope (clang supports them; found while
scoping (3)):** the later atomic extensions — FEAT_LSE128 (LDCLRP / LDSETP / SWPP), FEAT_THE (RCWCAS /
RCWSWP / RCWCLR / RCWSET and their S / pair forms; the pairs need FEAT_D128), FEAT_LSFE (LDFADD /
LDFMAX(NM) / … and ST* aliases on H / S / D), FEAT_LSUI (LDT<op> / SWPT / CAST / CASPT) — each its own family.
**Scope (user, 2026-09-27: "we don't need to support everything *now* -- we just don't want ad hoc/arbitrary
omissions just because we don't need it now"):** every A64 extension clang supports is in scope, SVE/SVE2 and
SME/SME2 included — sequencing is free, but no family is dropped for lack of a consumer.  Beyond the families
above: FEAT_MTE (IRG / GMI / SUBP(S) / ADDG / SUBG / STG / LDG / STGP / …), FEAT_MOPS (CPY* / SET*), FEAT_LS64
(LD64B / ST64B*), FEAT_GCS, FEAT_CSSC (ABS / CNT / CTZ / SMAX / SMIN / UMAX / UMIN reg & imm), FEAT_SYSREG128 /
FEAT_SYSINSTR128 (MRRS / MSRR / SYSP), FEAT_RPRFM (RPRFM), FEAT_PAuth_LR (PACIASPPC / AUTIASPPC / RETAASPPC /
PACIA171615 / …), CHKFEAT and the other newer hint / system forms with their own syntax (GCSB DSYNC, STSHH,
CFP / DVP / CPP / COSP RCTX, BRB, TRCIT, TLBIP, SMSTART / SMSTOP), SVE/SVE2(.1), SME/SME2 — and the named
system registers: `sysRegByName` knows ~70 of the hundreds clang names (the generic
`s<op0>_<op1>_c<n>_c<m>_<op2>` form reaches any).  Newer LLVM only (Apple clang 21 rejects them; take them
when the reference clang does): FEAT_TLBID's optional Xt on the broadcast TLBI operations, DC GBVA / ZGBVA.
**Also open (found by reviews, 2026-09-29):** outside the instruction parsers a rejected
line can still emit: a data directive with trailing text or a later bad value (`.ascii "ab" x`, `.uint32 1
2`, `.int8 1, 300`, `.zero 4 x`, `.fill 2, 1, 7 x`, `.balign 8 x` padding in text) writes its bytes before
the error, and a label prefix on a rejected line (`L1: ldr x0, [x1] x2`) is still defined.  Harmless (an
error aborts the file) but the same "a rejected line emits nothing" rule; `lineRejected` in `parse_test.bn`
checks bytes but not fixups.  And x64's Intel-syntax parser reads a '$'-leading
operand (`call $foo`, `mov rax, $5`) as a symbol reference, where clang rejects it (the shared lexer takes
'$' in names for AArch64 / arm32, where clang does; an undefined, undeclared symbol still fails at the end).  And
aarch64 `bl sym@PLT` / `b sym@PLT` — and x86-64 `call sym@PLT` / `jmp sym@PLT` / `jcc sym@PLT`, since
`331b13ee4` — is accepted and the `@PLT` dropped (a plain branch fixup) on both formats:
clang rejects `@PLT` on Mach-O ("invalid specifier"), and on ELF keeps a temporary target's own symbol for it
(`R_AARCH64_CALL26 .Lg`, where we relocate against the section — the same linked result).  Fix: carry the
specifier into the fixup (a PLT branch kind), which the Mach-O writer rejects and the ELF writer keeps against
the label (found 2026-09-30 by the review of the local-labels commit).  `xbegin sym@PLT` (binate `387ee9af8`) is
the same on Mach-O, a BRANCH there; on ELF it keeps the PLT (x64.FIX_REL32, where a plain `xbegin` is
FIX_REL32_PC), but FIX_REL32 is also a plain call's kind, so it needs the same PLT branch kind.

### Loud miscompiles / wrong rejections found by the forwarder audit (not forwarder-specific) — 🟡 IN PROGRESS (claimed 2026-09-26, work-1 — user: "take on the bugs that you filed"; found 2026-09-26, work-1; agents' repros, not yet independently re-verified)

Each needs a test (xfail'd) + triage; grouped here so none is lost.
- **Generic body referencing a const/var of a package the consumer doesn't import directly** builds,
  then panics at run time "internal error: unresolved selector in IR-gen" in every mode:
  `RegisterFuncExterns` (`irgen/gen_register_import.bn:221-292`) registers only funcs; nothing
  registers a non-direct package's consts/vars.
- **Method value bound to a pointer-receiver method of a generic struct local** (`var mg = b.Get`,
  `func (b *Box[T]) Get()`) → SIGSEGV in LLVM, native and VM (non-generic works).
- ✅ FIXED (binate `b576ece21`, 2026-10-12, work-4 — the call form is now generated as `defer { <call> }`, so its
  callee resolves as an ordinary call's; conformance `spec/14-statements/191_defer_method_generic_imported`)
  **ICE `defer of an unresolved method call`** (`gen_defer_build.bn:168`) for `defer x.M()` with x a
  generic instance (local or cross-package), and for `var p = &home.S; defer p.Inc()`.
- **Cross-package non-generic method expression drops the receiver in the checker:**
  `home.S.Sum(s)` → "wrong number of arguments"; `*func(home.S) int = home.S.Sum` → "cannot assign
  *func()int to *func(S)int" (local `S.Add(s, x)` works).
  Note (2026-10-01, work-3): since the type-name-as-value check (binate, `check: a type or interface name
  read as a value is an error`, not yet landed when written), `pkg.T.M` is rejected earlier with "T is a
  type, not a value" (checkSelectorExpr checks `pkg.T` as an expression before the method lookup) — the
  error text above changes; the fix still needs the qualified-type branch before checkExpr(c, e.X).
- **The `.bn` checker rejects a forward-referenced interface parent** (`interface LSub : LBase` before
  `LBase` → "undefined: LBase"), violating `decl.order.forward` (the `.bni` scope builder accepts it).
- **`impl *home.Box[T] : Peeker[T]` in a third package is rejected** ("cannot define methods or impls
  on types from other packages"), though `iface.crosspkg.no-orphan` allows impls in any package and
  the non-generic `impl *home.S : Summer` is accepted.
- **Explicit type argument `*Iface` rejected:** `glib.Id[*Loc](s)` → "cannot assign *Loc to *Loc"
  (`@Loc` works); likely `check/check_generic.bn:212-214` building `MakePointerType(TYP_INTERFACE)`
  instead of an interface-value type.
- **A `.bni` `var V int` with no `.bn` definition** builds; a write or `&` panics at run time
  ("unresolved selector") even with a direct import.  Spec position unchecked.
- **After the native backend fails to emit a package's object, bnc still links** and reports an
  unrelated undefined symbol instead of the emission failure.
- **Spec mismatch:** `pkg.expose.dep` says a pure forwarder emits no code/storage, but its object
  defines `__Package`, `__pkg_info`, `__pkg_funcs`, `__pkg_satfrag` and `__ifaceid` copies.
- **Unverified:** the REPL (`repl/ir_imports.bn`) has no equivalent of `registerGenericBodyExternDeps`.

### Compile time is superlinear in function size — iropt mem2reg, the native allocator/liveness passes, and the compiler-wide copy-per-append `slices.Append` — 🟡 IN PROGRESS (claimed 2026-12-03, work-1: binate `531605e4f`, `1a812c190` and `e58e57404`, landed from the declaration-count entry, already fix parts of it) (found 2026-09-27); its native-analysis part and the residual terms work-3 took on are DONE (plan-native-analysis-scaling.md stages 1–4; binate `e3babf99e`, `ba076e293`, `8b7cac1e2` for ir.AddBlock / AddFaultPad's block lists, the assembler's symbol hash, spansClobber and buildSuccs, 2026-10-24); iropt mem2reg and the general slices.Append sweep stay OPEN (unclaimed)

**Severity: major (a single large function compiles in tens of seconds; the cost roughly quadruples per
doubling).** Found while fixing the arm32 `UnhomeID` blowup, with a generated `main` holding N copies of
`h = seed; for i := 0; i < len(xs); i++ { h = mix(h, f(xs[i], K)) }; testing.Println("bN", h)`.  With
the `UnhomeID` fix in, compile time still grows ~×3.5–5 per doubling of N on all three native targets:
-O0, N=800: arm32 5.8 s, aa64 ~7 s; -O2, N=800: aa64 21.8 s, x64 24.4 s, arm32 25.8 s (N=400: ~3.5 s).
Profiles (`sample`, top of stack):
- **-O2:** iropt mem2reg's alloca analysis (`analyzeAlloca`, `allocaDefBlocks`, `blockReferencesAlloca`,
  `blockUsesAllocaNonLoadStore`) plus `slices.Append[@ir.Instr]` — together most of the samples, and the
  same on every target (so the LLVM path pays it too).
- **-O0 native:** `DomInfo.Dominates` called from `AllocateRegisters` (~28%), liveness
  (`blockLiveBefore` + `livenessFixpoint`, ~23%), `blockReferencesValue` (~14%), `AggLoadElidable` →
  `blockAllocaOnlyLoadStore` (~7%), `sortIntervalsByStart` (~5%).
- **Pervasive:** `pkg/stdx/slices.Append` allocates len+1 and copies on every call (documented O(n)) —
  and it cannot be made amortized: a Binate slice is a view with no capacity (not a Go slice), so the
  fix is always to build such lists with `std/containers/vec` instead of `Append`;
  it has 779 non-test call sites in the compiler tree (irgen 41 files, check 25, iropt 20, codegen 13,
  parser 12, native …) plus 63 per-type `appendXxx` helpers, so every loop that builds a list sized by
  the function (instructions, values, uses, blocks) is quadratic.
**Fix:** per hot spot, replace the per-query rescans with a precomputed index (e.g. per-alloca use/def
block sets computed once; dominance by DFS pre/post numbering so `Dominates` is O(1); per-value
block-reference sets), sort intervals with an O(n log n) sort, and move function-sized list builds to
`vec.Vec` (amortized) — starting with the sites these profiles name, then a sweep of loop-built
`slices.Append` sites.  Needs a decision on scope/order.

**Progress (work-1, 2026-12-01..03, from the declaration-count entry; claude-todo-done.md):** `Dominates` by DFS
numbering, the register allocator's stable merge sort, loop depths and successor lists without rescans (binate
`531605e4f`); semi-NCA idoms, DF walks that stop early, LICM's headers once, jump threading's block index
(`1a812c190`); a wide phi in mem2reg, phi elimination and the allocator's lists (`e58e57404`); mem2reg's
per-alloca walk over its own key blocks (`295d047e7`); IR-gen's locals by name through an index (`46e2e3303`); its
fault pads matched by an interned live-set id, its releases walking the releasing bindings (`c601a41fa`); the
native allocator's positions in a loop-depth order, so a loop stays together, and its tie partners ranked by loop
weight (`a4839eb61`); dead-phi elimination's worklist and LICM per loop (`764d5c5b8`); loop bounds-check
elimination's per-function context (`b3737f3e6`).  Open, measured with N
loops `for i := 0; i < x; i++ { s = s + i }` and N locals declared at the top, each used in its own loop:
- at -O1, native 0.25 / 0.56 / 1.20 s at 4,000 / 8,000 / 16,000 loops since `764d5c5b8` (13.1 s at 16,000
  before `a4839eb61`), about 2.1x per doubling.  Profiled 2026-12-07 at 16,000: the largest term is the native
  allocator's liveness (livenessFixpoint, ~22% of samples): LiveIn / LiveOut are dense bitsets over Globals
  (every value upward-exposed in some block) for every block, so a sweep is O(blocks x globals) in time and
  memory -- at 16,000 loops ~48,000 blocks x ~32,000 globals, ~380 MB of bits.  Sparse liveness (per value, a
  backward walk from its uses to its def; or per-block sets of the ids actually live) would be linear in the
  live ranges' total size, but it changes how LivenessInfo answers IsLiveIn / IsLiveOut / LiveInIDs /
  LiveOutIDs for every pass that asks: a design question (the allocation, and the output, stay the same);
- at -O0, native 0.82 / 2.33 s at 8,000 / 16,000 loops: PlanFrame's alloca sharing (placeSharedAllocas ->
  planSharedAllocas: allocaShare.interference and blockIns, then firstFitOffset) compares the allocas pairwise;
  slot assignment by live interval would be linear-ish but lays the frame out differently, so the output
  differs: a design question as much as a fix;
- IR-gen's VM fault pads: each new binding, an `int` too, still makes a new (empty) pad at the next faulting op
  or call, since a pad's live set covers every binding's slot (kept so the output stayed byte-identical);
  keying it on the releasing bindings alone would share those pads (fewer pads and instruction ids, VM-only
  output changes) -- a choice for later, not a quadratic;
- the general `slices.Append` sweep (one more site, 2026-12-07: check's `byNameReads.addOf` appends to five lists
  per read, so the by-name walk's scan of a declaration that reads N names is O(N²)).

### asm arm32: clang's messages bnas does not give yet -- 🔴 OPEN, unclaimed (LOW; recorded 2026-11-09, work-2, through the arm32 ISA plan, done/plan-asm-arm32-isa.md)

bnas assembles the arm32 instructions clang takes (stages 1-4 of the ISA plan) with clang's encodings and, where
both reject, mostly clang's messages; these message differences are left (no encoding differs):
- A name that names no instruction: clang suggests some ("invalid instruction, did you mean: vld1, vld2?") where bnas
  says "invalid instruction", or "expected register" for a name that starts none bnas knows; clang reads an `s`
  after any unknown name as a flag-setting suffix ("instruction 'vqrdml' can not set flags, ...").
- VMRS / VMSR in some feature contexts: `vmrs r0, mvfr0` (and mvfr1, fpexc, fpsid) with `.fpu none` is clang's
  several-fixes message where bnas names VFP2; mvfr2 bnas names FPARMv8.
- clang's generic register-list message for `{d1-r2}` where its vector-list reader does not run ("duplicated
  register (fpinst2) in register list"); a lone `$` in an expression ("invalid token in expression"); a VMOV lane
  written as a label difference; `#1.0+0` (the lexer's message).

### bnas and clang (or GNU as) differ on `.comm` of a `.Ltmp` name and on an x86-64 ELF `@PLT` branch to a local symbol — 🔴 NEEDS DECISION (found 2026-12-07, temp-4, a review's probes of the `.Ltmp` naming; re-probed 2026-12-07, work-7: the two reference assemblers disagree in each; pre-existing)

- `.comm .Ltmp0, 4, 4`: bnas rejects it ("a temporary label cannot be global or weak").  clang accepts it but
  makes no common -- the name is left out of the symbol table on arm32, aarch64 and x86-64 ELF, and a reference
  to it fails ("Undefined temporary symbol .Ltmp0") -- while GNU as (x86-64) makes a common named `.Ltmp0`.
  Options: keep rejecting (recommended: clang's directive makes nothing a program can use), make the common as
  GNU as does, or drop it as clang does.
- x86-64 ELF `call .Ltmp1@PLT`, `jmp g@PLT`, `jne .Ltmp1@PLT` and `lea rax, [rip + .Ltmp1@PLT]` to a symbol in
  the same section, local or temporary: clang keeps an R_X86_64_PLT32 against the symbol (a `.Ltmp1` then
  stays in the symbol table); GNU as 2.42 resolves each in place (and shortens the jumps), and so does bnas --
  x64_tls.bn says the rip form follows GNU as.  aarch64 (`bl .Ltmp1@PLT`, resolved in place) and arm32 (`bl g`,
  R_ARM_CALL) agree with clang already.  Options: keep following GNU as (both outputs run the same), or keep
  the relocation as clang does, in the branches and the rip form together.

### bnas lists a redefined alias's earlier definition as `.Ltmp<n>` on ELF, where clang lists it under the alias's name — 🟡 IN PROGRESS (claimed 2026-12-07, work-6, self-drive batch); was 🔴 OPEN (minor: a symbol name differing from clang's; found 2026-12-07, temp-4, a review of the `.Ltmp` numbering change; pre-existing)

On arm32 ELF, `x: nop` / `y: nop` / `A = x` / `.short A` / `A = y` / `.short A` keeps both relocations against A's
definitions; clang lists the earlier one under the alias's own name (two symbols `A`), where bnas lists the hidden
alias of the earlier definition (hideAliasUses, asm/parse/parse_alias.bn) as a generated label, `.Ltmp<n>`, numbered
past the numeric labels' instances.  Fix: list a hidden alias under the name of the alias it hides, probed against
clang on arm32 and aarch64 ELF (the relocations name the symbols by index, so two of one name are fine).  Probes
(session scratch, not durable): the review's rev_b13/c*.txt `hidden`, `hidden2`.

### asm: two general differences from clang — a symbol defined nowhere needs `.global`, and a constant cannot be used before its definition — 🟡 IN PROGRESS on (b) (claimed 2026-12-07, work-2's 2026-12-07 self-drive batch (user: "roll it in with another self-drive batch (of 10 total?)"); was 🔴 OPEN, unclaimed; (a) DONE, binate `7635c907e`), DECIDED 2026-11-02: match clang on both (found 2026-10-28, work-2, the arm32 2a review's probe lists)

(b) A constant used before its definition (`add r0, r1, #K` and then `K = 4`) is an error in bnas ("'K' is
not a constant defined before this line"); clang takes it (E2810004).  It is rejected on all three architectures
(with other messages on AArch64 and x86-64) and predates the arm32 work.

(b) also covers the forms `.set` / `.equ` / `.equiv` took on (2026-10-30, temp-5, review of the `.set` change; each
behaves the same with `=`, checked against the bnc-0.0.17-pre3 bnas): `b K` then `.set K, 4` is rejected ("a constant
must be defined before use"), and on Mach-O a forward `.set D, l2 - l1` between non-temporary labels is rejected
("…different sections or atoms is not a number"), where clang folds it to 8.

**Decided 2026-11-02** (user: "Go with your recs"): match clang on both, on all three architectures.  (b) A constant may be used before its definition (`=`, `.set`,
`.equ`, `.equiv`).  An encoding can depend on the value (an arm32 immediate, the size of an x86-64 immediate or
displacement), so forward constants are evaluated before encoding: in a pre-pass for those that read no label
address, after layout for those that do (`l2 - l1`).

### bnas takes some AArch64 forms clang rejects: ELF relocation operators and `@PLT` on Mach-O, and `bl foo@GOT` the other way — 🔴 NEEDS DECISION (found 2026-12-07, temp-4, a review of the memory-offset change; re-probed 2026-12-07, work-7, which found the label-difference parts decided; pre-existing)

- Decided already, no change: a label difference fixed at assembly where clang reads only a constant
  (`prfm #(l2 - l1), [x0]`, `lsl x0, x1, #((l2 - l1) - 1)`, `add x0, x1, x2, lsl #(l2 - l1)`, as in a
  logical immediate, MOVK and a TBZ bit) is plan-aa64-asm-symbols.md decision (a) "Anywhere" (user,
  2026-10-05: a superset of clang); and the fold across Mach-O atoms with no `.subsections_via_symbols`
  (`mov x0, #(_b - _a)`, a memory offset), where clang says "unknown AArch64 fixup kind!", is binate
  `9754ddf2f`'s, on purpose ("it reaches instruction immediates too").
- On Mach-O bnas maps an ELF operator that has a Mach-O relocation -- `:lo12:` (PAGEOFF12), `:got:` /
  `:got_lo12:` (GOT_LOAD_PAGE21 / PAGEOFF12), a plain `adrp x0, _f` (PAGE21), `bl _f@PLT` / `b _f@PLT`
  (BRANCH26) -- and its writer rejects one that has none (`:abs_g*:`, `:prel_g*:`, the TLS operators).
  clang (arm64-apple-macos) rejects every one ("unknown AArch64 fixup kind!", "ADR/ADRP relocations must
  be GOT relative", "invalid specifier '@PLT'").  On ELF bnas rejects the Mach-O `@` specifiers as clang
  does (parseLabelTail); with the format not yet known while parsing, the writer maps those too.  The
  `@GOTPAGEOFF` fix (binate `d09f6f211`, done log) takes `:got_lo12:` on Mach-O as its spelling.  Options:
  reject them on Mach-O as clang does (also where the format is decided after parsing), or keep the
  mapping as a superset.
- clang takes `bl foo@GOT` (ELF and Mach-O) as a plain call to foo, dropping the specifier; bnas rejects it
  ("unsupported symbol specifier").  Recommended: keep rejecting.

### asm ELF: an instruction in a data section aligns the section to 4, where clang leaves it 1 — 🔴 OPEN, DECIDED 2026-11-02: keep bnas's alignment, unclaimed (found 2026-10-26, work-2, comparing arm32 objects with clang's for the `.ARM.attributes` work; its part (b), arm32 `bl` to a local label, DONE binate `e7ea2d33a`, see the done log)

An instruction in a data section (`.section data` / `.uint8 1` / `bx lr`; on AArch64 `ret`) gives the section
alignment 4 in bnas, 1 in clang (arm32 and AArch64; x86-64 matches).  The assemble tests compare those objects by
their symbols only.

Probed 2026-11-02 (temp-5): every arm32 and AArch64 instruction raises its section's alignment to 4 (MinAlign in
each emit32), as GNU as does (binate-ci's arm-linux-gnueabihf-as and aarch64-linux-gnu-as give the data section 4);
clang leaves it 1, and on arm32 also leaves an executable section other than `.text` (`.section mycode,"ax"`
holding `bx lr`) at 1, where AArch64 clang gives that one 4.  Neither clang nor GNU as pads (after `.uint8 1` the
instruction is at offset 1), and MinAlign adds no padding either.

**Decided 2026-11-02** (user: "(a)"): keep bnas's rule, GNU as's -- a section holding an arm32 or AArch64
instruction is aligned to at least 4 -- as a deliberate difference from clang, whose alignment 1 lets the linker
place code at an address that is not a multiple of 4.  **Fix:** make the assemble tests' cases full-layout goldens
of bnas's layout, each noting the difference from clang.

### bnas AArch64: `;` is rejected, where clang takes it as a statement separator on ELF and a comment on Mach-O — 🔴 OPEN, NEEDS DECISION (work-7 self-drive batch 2, 2026-12-07: the reject is deliberate, see below) (minor: valid input rejected; found 2026-12-07, work-6, probing alias redefinitions on one line)

`nop; nop` assembles to two `nop`s with clang -target aarch64-linux-gnu and to one with arm64-apple-macos (the rest of
the line a comment); bnas rejects the line on both ("unexpected character ';'").  The `;` separator change (binate
`fb4b124f3`, in the done log) made `;` separate statements on arm32 and x86-64 and left AArch64 rejecting it.  Fix: on
AArch64, `;` separates statements in an ELF object and starts a comment in a Mach-O one, probed against clang (with the
object format unknown -- a library caller's -- as the format decides it), with parse unit tests of both.

**Decision needed (work-7, 2026-12-07).**  The rejection is deliberate: the AArch64 text assembler's first version
(binate `0df814a41`) listed `;` among the lines clang accepts that bnas rejects, "a comment on Mach-O but a statement
separator on ELF (so the same line would mean different things per target)" (TestGoldenDeliberateRejects' doc, in
asm/parse/aarch64_golden_test.bn).  What clang does, probed with `clang -x assembler` (no preprocessor): on ELF `;`
separates statements (`nop;;nop`, `; nop`, `l: ; nop` as written), and inside a string, a character literal or a
`/* */` it is text; on Mach-O it starts a plain line comment, with no `/*` or quote inside it counting (`nop ; /* x`
then `nop` is two nops), as bnas reads x86-64's `#` and arm32's `@`.  (`clang foo.s` for an Apple target runs the C
preprocessor first, `-x assembler-with-cpp`, so there a `/*` inside the comment does open a block comment; it does
not for a Linux target.)  clang's own `-S` output for arm64 Darwin writes `;` comments on most lines (`_f: ; @f`,
`mov w8, #59 ; =0x3b`), which bnas cannot assemble today.  Options: (a) match clang by object format -- a separator
in ELF, a comment in Mach-O, an error naming the missing format when it is not known (a library caller that set
none); about 40 lines in asm/parse/parse_comment.bn and parse.bn (ParseLine already re-reads a line whose `.arch`
changes its comment rules) plus tests.  (b) Keep rejecting it, as the deliberate reject says, and close this entry.
Recommendation: (a), for clang's own Darwin output.

### asm text: string escapes and directive-name case differ from clang — 🔴 OPEN, unclaimed (found 2026-10-26, work-2, review of the `.ARM.attributes` change)

(a) bnas's lexer decodes and checks the escapes of every string token, so a line with an escape it refuses fails
before any directive sees it; clang's lexer only skips the character after a `\`, and a directive that decodes
escapes (`.ascii`, `.asciz`, Tag_also_compatible_with) checks them then, while one that takes a string as written
(`.eabi_attribute` for every other string tag) never does: `.eabi_attribute 5, "a\qb"` writes `a\qb` in clang,
"unknown escape sequence" in bnas.  (b) `\'` is accepted in a bnas string; clang rejects it ("invalid escape
sequence (unrecognized character)", `.ascii "a\'b"`).  (c) A `\x` escape above 0xFF is an error in bnas (by its
lexer's no-truncation rule); clang keeps the low byte (`.ascii "a\x141"`).  (d) clang matches the names of its
generic directives in any case (`.GLOBAL`, `.ASCII`, `.FPU`, `.EABI_ATTRIBUTE`) but not ELF's section directives
(`.TEXT`: "unknown directive"); bnas matches every directive name as written.  **Fix:** decide each with the user;
for (a), string tokens carrying their escape errors to the directives that decode them.

### bnas rejects a literal-pool operand computed from a label difference, and a constant holding one not fixed at its definition, where clang evaluates them at the pool — 🔴 OPEN (minor: valid input rejected; found 2026-12-07, temp-4, a review of the literal-pool label-difference change; pre-existing)

clang evaluates a literal-pool operand where the pool is emitted, whatever its form: forward across Mach-O atoms, `ldr
x1, =((_end - _start) >> 2)`, `=((_e - _f) * 2)` and `=((_e - _f) - (_e - _f))` fold to 4, 16 and 0; a constant `x =
_e - _f` defined before `_e`, loaded twice (`ldr x1, =x`), is one shared entry, folded; and arm32's `ldr r0, =(ext -
.)` is an R_ARM_REL32.  bnas evaluates the operand at the load and keeps for the pool only a location minus another
plus a number (AArch64), so it rejects the computed forms ("takes only a number added or subtracted"), the constant at
its definition, and arm32's difference.  (In data clang rejects `.quad (_e - _f) * 2` written before `_e`: this is the
pool's.)  Fix: keep the operand itself in the entry and evaluate it where the pool is emitted, its `.` the load's
location, and a constant's likewise.  Probes (session scratch, not durable): the review's rev_b9/n6, n7, n9, cdef,
cshare and a32x.

### bnas keeps a label difference across Mach-O atoms a SUBTRACTOR pair under `.subsections_via_symbols`, where clang folds it — 🔴 NEEDS DECISION (found 2026-12-07, temp-4, working on the literal-pool forward-difference entry; pre-existing)

With `.subsections_via_symbols`, clang folds a difference of two labels in different atoms of one section to a number
when both are defined where it is evaluated and no fragment boundary (an alignment) lies between them: `_f: nop` /
`_e: ret` / `.quad _e - _f` is the word 4, on arm64 and x86-64 alike, and so is a literal-pool entry `ldr x1, =(_e -
_f)`, forward or backward (clang evaluates an entry where the pool is emitted).  bnas's fixedDistance
(asm/parse/expr_diff.bn) keeps every difference across atoms unfixed under the directive -- the linker may move atoms
apart, which a folded number would not follow -- and writes a SUBTRACTOR + UNSIGNED pair in data.  Without the
directive both fold.  Decide: follow clang (fold, as its objects do), or keep the pair (right whatever the linker
does, but not clang's bytes).  Probes: clang `--target=arm64-apple-macos` and `--target=x86_64-apple-macos` on the
shapes above.
Related (2026-12-07, work-2, binate `fdf03dd45`): for a constant's difference across atoms under the directive
(`N = _b - _a`), which clang folds too, the user chose "Keep rejecting (Recommended)" -- the linker may move or
drop the atoms; without the directive a constant's (and an x86-64 operand's) such difference now folds whatever
lies between or after, as clang's assignment does.  The rule for a difference written in data is unchanged.

### A raw interface box of a name-less pointee carries no owning slot-0 dtor — blocks `unsafe_cast` `*I -> @I` — 🔴 OPEN (filed 2026-10-17, work-3, split out of the entry below)

A box's `(T, any)` / `(T, I)` vtable row has slot 0 = the owning dtor, which a MANAGED interface value calls
when it drops its data.  For a RAW box of a name-less pointee (isBoxableNamelessType: a pointer to a slice,
array, function value, pointer or interface value) irgen/gen_iface.bn leaves slot 0 null — "a RAW iface
BORROWS, so its any-block slot-0 dtor is never called".  That is correct today, but it is what makes the
decided `unsafe_cast` raw -> managed interface conversion (entry below) unsound: asserting such a raw value
managed yields a managed value whose drop frees the cell without destroying the pointee (e.g. the elements
of a `@[2]@Node`) — a leak, reproduced on LLVM and native when the conversion was implemented.  The dynamic
type is not known statically, so the checker cannot exclude it.  Fix: give every box row its owning slot-0
dtor, raw-only boxes included (queue the dtor body whenever a row is created), then implement the entry
below.  Also check whether gen_iface.bn's "boxing a managed pointer to an anonymous managed struct into `@any`
is not yet supported" panic is still reachable (a direct `var a @any = p` of a `@struct { q @Inner }` compiles
and runs).

### Should `unsafe_cast` convert a RAW interface value to a MANAGED one (`*I -> @I`, `*I -> @J`)? — 🔴 OPEN, DECIDED 2026-10-03, BACK-BURNERED (raised 2026-10-03, work-3, review of the unsafe_cast interface-widening change)

§8.7 lists `*T -> @T` (raw pointer -> managed pointer, asserting a management header at the pointee's
`-2W`) among unsafe_cast's additions, but says nothing about interface values.  The checker today:
`unsafe_cast(@T, r)` with `r *I` (raw interface value -> managed CONCRETE pointer) is ACCEPTED — the
narrowing branch puts no kind constraint on it — while `unsafe_cast(@I, r)` / `unsafe_cast(@J, r)` (raw
interface value -> managed interface value) is REJECTED, with the interface-to-interface message (which
advises a type assertion, and `x.(@J)` on a `*I` is itself forbidden by §11.12 `iface.assert.kind`).
Options: (a) allow raw -> managed between interface values as the interface analogue of `*T -> @T` (the
data word asserted to carry a header; a same-interface or widening vtable), lowering through the upcast;
(b) reject it, and also reject `*I -> @T` for consistency, with a message that names the problem;
(c) leave as is.  Recommendation: (a) — §8.7's `*T -> @T` already sanctions the assertion, and (b) would
take away an accepted conversion.  Whichever: the diagnostic for a rejected raw -> managed interface
conversion should say that, not "recover a narrower interface".
Decision (user, 2026-10-03: "3, 5, 8, 9: go with your recs (though for 9 probably bnlint should complain about it)"): option (a) — allow it, as the interface analogue of `*T -> @T` (the data word asserted to carry a management header; a same-interface or widening vtable), lowered through the upcast; `genIfaceUpcast`'s raw -> managed panic and the checker's "does not convert a raw interface value to a managed one" message (with its TODO) go.  Spec §8.7 bullet plus tests (identity and widening, refcount-neutral).
Back-burnered 2026-10-03 (work-3, self-drive): an implementation (checker branch, genIfaceUpcast taking
"may assert managed", conformance spec/08-conversions 028) was written and reviewed, then withdrawn — not
landed — because the assertion is unsound until a prerequisite exists.  (1) PREREQUISITE (its own entry
above, "A raw interface box of a name-less pointee carries no owning slot-0 dtor") — a raw box's
`(T, any)` / `(T, I)` vtable row leaves slot 0 (the owning dtor) null for a NAME-LESS pointee ("a raw iface
borrows, slot 0 is never called", gen_iface.bn), and for an anonymous managed struct / managed func-value
pointee no owning dtor is wired at all (a managed `@any` of one is an IR-gen panic, "FU4 Part B").  So
`unsafe_cast(@any, r)` of a raw box of `@struct{ p @Inner }` produced a managed value whose drop freed the
cell without releasing `p` — a leak, reproduced (refcount +1 on LLVM and native).  The dynamic type is not
known statically, so the checker cannot exclude it: every box row must carry its owning slot-0 dtor (queue
the body even for raw-only boxes; wire anonymous structs — `RegisterModulePendingDtor` /
`boxSlot0DtorName` skip TYP_STRUCT with no name — and managed func values).  (2) The review also found a
NAMED raw interface source (`type NB *B`; `unsafe_cast(@A, nb)`) accepted and miscompiled: the checker built
the managed form from the peeled source (cast rejects a named source's widening), and
`irbuild.EmitIfaceUpcast` reads `.Elem` without peeling, so the slot offset stayed 0 (LLVM / native crash;
the VM peels and is right) — the checker must reject a named source unless the interfaces are identical, and
EmitIfaceUpcast must peel (its own entry, "`irbuild.EmitIfaceUpcast` reads the interface off `.Elem`…").

### An expose "diamond" (`expose "P"` plus `expose "Q"` where Q itself exposes P) is an "exposed by both" error — 🔴 NEEDS DECISION (raised 2026-10-03, work-3, review of binate `bcf90223e`; code reading)

`checkExposeCollisions` (check/check_expose_collision.bn) compares the NAMES each expose surfaces, not the
declarations they denote, so a forwarder with `expose "P"` and `expose "Q"`, where Q's `.bni` itself has
`expose "P"`, reports every P name as "exposed by both `P` and `Q`" — although both paths reach the same
declaration and the second re-exports nothing new.  `bcf90223e` made a repeated `expose` of the SAME package
idempotent; this is the transitive case.  Spec `pkg.expose.conflict` (§16): "a name reachable through two
expose declarations … is a compile error", amended for the same-package case only.  Decide: (a) keep it an
error (the forwarder should drop the redundant `expose "P"`; a bnlint rule could say so), or (b) accept it
when both paths denote the same declaration (compare the defining package and declaration, not the name),
spec to match.  Needs a conformance test either way.

### Language feature (design): an annotation that keeps a function's frame from being optimized away — 🔴 OPEN, DESIGN (raised 2026-10-09 by the user, closing the debug.Callers -O2 entry: "As a todo, we can perhaps ponder an annotation that prevents the eliminiation of certain frames.")

`debug.Callers` promises no particular frames: at -O1 and above LLVM makes a tail call a sibling call on
every target (the caller's frame is gone before the callee runs), and the native inliner folds small
callees into their callers.  A program that wants a frame to show up in a captured stack (a stack-trace
anchor, a debugging helper) has no way to ask for it.  Ponder an annotation on a function declaration
that keeps its frame: the function is never inlined into a caller, and its calls are never made sibling
calls (in LLVM, roughly `noinline` plus `"disable-tail-calls"="true"`; natively, an inliner exclusion —
the native backends make no sibling calls today).  Open questions: the spelling (the existing `#[…]`
annotations: `#[build]`, `#[c_export]`); whether it constrains the function's own calls, its callers'
inlining of it, or both; what the VM does (its frames are never removed); and whether `debug.Callers`
should then promise those frames.

### A cycle through a generic's layout is reported once at each place that reads it — 🔴 OPEN, back-burnered 2026-12-07 (work-7 self-drive batch 2: the narrow fix moves other cycles' reports, see the last paragraph) (minor: one cycle reported twice; found 2026-10-28, work-7, review of the constant form of the abstract-declaration wait; reproduced on main for a type being collected; pre-existing)

`type Cyc[T any] struct { v T; a [sizeof(Cyc[T])]uint8 }` with `type N struct { v int64; a [sizeof(Cyc[int8])]uint8
}` reports "cyclic type definition involving `Cyc`" twice: in Cyc's declaration and at N's `sizeof`.  With the
constant form of the entry below (a constant read by a build its resolution started waits, binate `d9e37cfce`), a cycle
through a constant does the same: `type Bx[T any] struct { a [S]uint8; t T }`, `const S = sizeof(W[int64])`, `type
W[T any] struct { v T; p *Bx[T]; q [sizeof(Bx[T])]uint8 }` reports "… involving `Bx`" at W's `sizeof(Bx[T])` and
"… involving `W`" at S's `sizeof` (on main: one "constant definition cycle involving `S`").  An instance that still
waits is built on the flush's last round, which reports the cycle where its build reads a layout; a `sizeof` that
cannot wait — a type being collected, or a constant resolved on demand in that round (layoutNotBuilt,
check/check_layout_wait.bn) — reports it again where it reads the instance.
A real cycle through a generic type's copied method gets a second error at the selection: `type W[T any] struct { v T;
b Bx[T] }`, `type Bx[T any] struct { a [len(H[T].m(nil))]uint8; t T }`, `type H[T any] struct { z T }`, `func (h
*H[T]) m() [sizeof(W[T])]uint8 { … }`, with `var hb H[int16]` and `len(hb.m())` in main, is "cyclic type definition
involving `W`" at m's `sizeof` and "undefined: m" at Bx's selection; with `hh[T]().m()` (a generic function returning
`*H[T]`) in its place the second error is "… involving `H`" (found 2026-10-29, work-7, review of the method-copy wait;
on main at binate `b770fccd4`).
Fix: report a cycle once, e.g. a read
that cannot wait builds the waiting instance for the last time first, so the cycle is reported where it closes and
the read finds a built layout; unit tests for each form.
The copied-method forms report once on main (binate `dd1eaac17`); the `Cyc` and the constant forms remain.
Tried (2026-12-07, work-7, not landed): from layoutNotBuilt, a read that cannot wait builds the waiting instance
for the last time first (taken out of LayoutWaiting, or a blocked entry of LayoutRound).  It reports both forms
once, but where the instance waits for a declaration being resolved around the read, the early last build reads
that declaration mid-resolution, and 7 check tests failed: a function's signature read (TestLayoutWaitFuncCycle)
reported `undefined: g (in Bx[int64], …)` in place of the cycle, a copied method's cycle
(TestLayoutWaitMethodCopySiblings) added `undefined: m`, a `.bni` constant
(TestBniDeclsConstTypeCycleReportedOnce) reported `array length must be a constant integer`, and a constant or a
variable read (TestLayoutWaitConstCycle, TestLayoutWaitVarCycle) moved its report to the constant or the variable
(`constant definition cycle involving S`, `variable type cycle involving Q`); TestLayoutWaitMethodCopyCycle and
TestMethodCopyDemandWaitingInstance failed too.  A shape still to try: hold the read's report until the flush,
and drop it when the instance's last build reports a cycle -- the held report keeping the read's holding context
(heldReports) and instance naming, as errCyclicType at the read uses them.

### At the REPL, a statement whose build reads a declaration or a method copy still being resolved does not wait for it — 🟡 IN PROGRESS (claimed 2026-12-07, work-7/session ff6d76c5, self-drive batch 2); was 🔴 OPEN (minor: a valid statement at the prompt rejected; found 2026-10-29, work-7, review of the method-copy wait; from reading the code, not reproduced; pre-existing)

The waits for a declaration, or a copy of a generic's methods onto an instance, still being resolved
(check/check_layout_wait_decl.bn: DeclBatch.DeclStarts, declReadWaits, methodCopyReadWaits) are kept on the package's
declaration batch, and the REPL drops the batch once a prompt's declarations are checked
(check/check_pending_tentative.bn, check/checker_persistent.bn: `c.Batch = nil`), so a statement or an expression at
the prompt is checked with none.  A prompt statement `var hb H[int16]`, with `type Bx[T any] struct { a
[len(hh[T]().m())]uint8; t T }`, `func hh[T any]() *H[T] { return nil }`, `type H[T any] struct { z T }`, `func (h
*H[T]) m() [sizeof(W[T])]uint8 { … }`, `type W[T any] struct { v T; p *Bx[T] }` declared before, should then be
"undefined: m", while the same statement in a function body compiles.  The flush's suppression of its last round
(batchDeclCollecting) reads the batch too, so letting the copy wait without one would report a false cycle from a
flush inside the copy.  Fix: reproduce it in the REPL's tests first; then give a prompt's statements the state the
batch carries for these waits (the starts and DeclReadWaited), with a REPL unit test.

### REPL: the wait for a forward-declared type's parked definition is too wide for an instance argument and too narrow for an instance body — 🔴 OPEN 🟢 LOW (found 2026-12-07, work-7, review of the self-drive batch's by-value wait; by reading, not run in a REPL)

The by-value wait (awaitsParkedDefinition, asked by embedsOpaqueStep: `var v F` waits while `type F struct { u U
}` is parked) has three gaps.  (1) Too wide: an instance with F as a type argument waits even where the generic
holds F only through a pointer (`type PBox[T any] struct { p *T }`, `var q PBox[F]`), because the walk deciding
whether an argument may bring an opaque type in (stepBringArg, check_opaque_args_walk.bn) asks the by-value walk
of the argument itself; it resolves once F does.  (2) Too narrow: a by-value use only an instance's body makes
(`func gf[T any](p *T) int { var x T; _ = x; return 0 }` at one prompt, `var n = gf[F](nil)` at a later one) is
still "cannot use an opaque type by value (in gf[F], ...)": instance bodies are checked after the declaration's
own check, with TentativeMode off (drainTentativeInstances, check_instance_state.bn), and an instance's
signature, read in the view of an earlier generation, has recordingUses false.  (3) A value-recovery assertion
`x.(F)` and a field selection through `*F` are rejected before any opaque walk (isValueRecoverable; "cannot
access field on this type").  Fix: let the checks of an instance made for a prompt declaration record what they
miss (bodies drained before the declaration decides whether it parks, or a declaration that can park after its
drain), then let the argument walk answer "may bring" for such a type without waiting; make (3) wait the same
way.  Tests: REPL check tests of each form, beside TestPendingByValueUseOfForwardTypeWaits.

### Spec: a function value's vtable has a third slot, `call_packed`, which the spec and the ABI document never mention — 🟡 IN PROGRESS (claimed 2026-12-07, work-7/session, self-drive batch 2); was 🔴 OPEN (minor: a cross-mode ABI fact missing from the spec; found 2026-12-06, work-7, review of the function-value data-word spec change; on main at binate `18558461e`)

The function-value vtable is `{dtor, call, call_packed}` (types/layout_offsets.bn FuncValueVtableCallPackedIndex is 2).
The bytecode VM calls a compiled function value through slot 2 (`call_packed`, the packed-argument entry), which every
compiled backend fills (codegen emit_funcvals.bn's `@__shimP.<m>`, native/aarch64/aarch64_funcvalue_packed.bn and
its siblings), and a VM-made value's slot 2 is the VM's TrampolinePacked (vm/vm_funcvalue_handle.bn ensureHandle).
Spec §7.13.9 `type.layout.func-value` and §10.8 `func.value.repr` give the vtable as `{dtor, call}`, and
docs/abi/03-dispatch-convention.md never names slot 2.  Each mode reads slot 2 of the other's values, so it is part
of the cross-mode contract.  Fix: the spec and the ABI document state the third slot and what it receives.

### REPL: a "source" mode, and a prompt declaration taking a loaded file's import name — 🔴 NEEDS DECISION (found 2026-11-27, work-7, the REPL's per-file import scopes, binate `ead38816c`)

Since binate `ead38816c` each file `bni -repl` loads has an import scope of its own, and so does the prompt, which sees
the program's top-level declarations but none of the loaded files' imports.  Two questions for the user:
(1) a "source" mode, which enters a file's imports and declarations as if typed at the prompt (the user, 2026-11-26:
making a file's imports available to the prompt "feels less like loading a file (like bnc and bni do), but more like
"sourcing" a file (as if it were entered at the repl)") -- wanted, and when?
(2) with a loaded file importing `testing`, `var testing int = 3` at the prompt is an ordinary declaration (no
warning), and the file keeps its import; in a program's files `pkg.import.conflict` rejects that pairing, and the
spec says nothing of the REPL.  Keep it accepted, or reject it at the prompt too?

### An alias whose array length reads a composite of a type pointing back at the alias is a "recursive alias" in one declaration order — 🔴 OPEN (minor: a valid program rejected; found 2026-11-09, work-1, review of the deep-nesting dependencies-first stage; on main at binate `f55523b7e`; pre-existing)

`type A = [len([2]U{})]uint8` declared before `type U struct { p *A }` is "invalid recursive type alias A" at U's `*A`;
with U declared first the program compiles (`len(a)` is 2).  Spec `type.alias.acyclic` forbids an alias's target
reaching the alias "directly or through other aliases"; here it goes through the distinct type U, behind a pointer, so
the program is valid.  The composite `[2]U{}` in A's length collects U on demand while A is being resolved
(ALIAS_RESOLVING), and U's field type `*A` names A, which resolvePendingAliasNamed reports as recursive.  Fix: needs
design -- an alias being resolved, reached through a distinct type behind a pointer, is not a cycle.  Test: conformance
regressions/alias-through-distinct-type-in-length, xfailed (binate `a384b3777`).

The same through an interface alias (found 2026-12-07, work-6, a review's probe): `interface I[T any] { M() [3]int; N(p
*([sizeof(T)]uint8)) }`, `interface IA = I[X]`, `var iv *IA`, `type X struct { b [K]uint8 }` and `const K = 16 +
len(iv.M())` is "invalid recursive type alias IA", then "cannot access field on this type" at the `iv.M()`: IA's
target reads X, whose length reads iv's type, IA, while IA is resolved.

### A generic method copied onto an instance, whose signature takes a size that depends on that instance, is rejected as a cycle in a `.bn` in some declaration orders — 🔴 OPEN (minor: valid programs rejected; found 2026-11-01, work-7, review of the `.bni` generic-instance method fix; on main at binate `e8fd48049`; pre-existing)

In a single-file `.bn`, `type W[X any] struct { b [sizeof(Box[X])]uint8 }`, `func (b Box[X]) Sz() [sizeof(W[X])]X { …
}`, `type Box[X any] struct { a [2]X; w *W[X] }`, `var B Box[int]` with `len(B.Sz())` in main is "cyclic type
definition involving `Box`" at W's `sizeof(Box[X])`, with Box declared first too.  Box[int] holds W[int] through a
pointer, so there is no cycle: with `var B` declared before Sz the program prints 24 (on a 64-bit target), and so does
it in a `.bni` an importer builds.  The copy of Sz onto Box[int], made while Box[int] is built, reads W[int]'s layout,
which reads Box[int]'s.  A second shape, a method taking the size of the Box[N] it is copied onto declared before Box,
compiles on main (binate `9cf7b1c18` dropped its test's stale xfail).  Root cause unknown — needs investigation: where
the copy is made when its read of the instance's layout cannot wait.  Fix: to design, with unit tests.  Test:
conformance regressions/generic-method-size-through-instance, xfailed since binate `aa74464a4`.

### A `.bni` constant reading a variable whose type names the constant is reported otherwise than in a `.bn` — 🔴 OPEN (minor: cycles reported with other or extra errors, and a valid program rejected; found 2026-10-31, work-7, review of the constant-variable length cycle fix; reproduced on main at binate `3fdd773a9`; pre-existing)

In a `.bni` (an importer building the package's scope), against a `.bn` twin of the same declarations: `func f(x
[3]int) [3]int`, `const K = len(f(V))`, `var V [K]int` (either order) was "constant definition cycle involving `K`"
and "array length must be a constant integer", where the `.bn` twin prints 3; it prints 3 since binate `7155cbe31`
(the walk takes `len(f(V))` by its head; claude-todo-done.md).  The rest, rechecked on binate main `7155cbe31`:
`const K = len(V)` with `var V [K]int` (either order), and `var A [len(B)]int; const K = len(A); var B [K]int`, get
the same two errors, where the `.bn` reports one "variable type cycle involving `V`" (`A`).  `const K = len(A) +
len(B); var A [K]int; var B
[K]int` is the K cycle and two length errors, `var U [K]int; const K = len(V); var V [K]int` the K cycle and one,
where the `.bn` reports the K cycle alone.  `type T [K]int; const K = len(V); var V T` is "the initializer of constant
`K` is not a constant expression", where the `.bn` says "cyclic type definition involving `T`".

Causes: resolveBniConstByName's pre-walk defines a variable its initializer names (defineBniVarByName) with an empty
visiting list, so a variable being defined (BniBuild.VarsDefining) is defined again, and the nested definition finds
the constant being resolved: a constant cycle; a length that reads the constant once its cycle is reported says it is
no constant, where the batch's is left without a value silently (not traced further); and bniVarOnDemand reports any
read of a variable being defined as a type cycle, where the batch defines it with a placeholder and blames it only
when it leaves an array length without a value (placeholderPoisoned, and notePoisonedConst through a constant).
Skipping a variable in VarsDefining in the pre-walk alone (tried with the crash fix) makes the second group match but
reports the third's K cycle with "variable type cycle involving `A`" besides, and still rejects the first.  Fix: give
the `.bni` build the batch's judgment -- a read of a variable being defined has the error type, and is a cycle only
when a length is left without a value by it, directly or through a constant -- skip a variable being defined in the
pre-walk, and report nothing more for a length reading a constant whose error is reported; a unit test per shape
against its `.bn` twin.
Also (found 2026-11-29, temp-5, review of the fix for a `.bni` constant undone with a build that waits; on binate
main `e2f9c012c`), each against its `.bn` twin, which reports the cycle alone, once:
- `func G() [K]int` with `const K = 16 + len(G())` is "undefined: G" besides the K cycle: the function
  counterpart of the first group.
- With `type N struct { v int64; p *Box[X] }`, `type Box[T any] struct { a [sizeof(T)]uint8 }`, `type T2 struct {
  d [J]uint8 }` and `type X struct { b [K]uint8 }`, `const J = 16 + K` and `const K = J` report the cycle at both
  J and K (and a length error at T2 and at X), where the `.bn` reports it at K; without T2, or without N and Box,
  the `.bni` reports one cycle.
- With `var V [K]uint8` declared first, so that V's length resolves K with no instance being built, and `type T1
  struct { c [sizeof(N)]uint8 }` (N as above), `const K = cast(int, sizeof(T1)) + cast(int, sizeof(T2))` gets a
  length error at X besides the K cycle and T2's: Box[X]'s build, done again, reads K's error.  The same
  declarations with no layout wait (T1 a `[16]uint8`) get the cycle and T2's alone.

Also (found 2026-12-04, temp-5, review of binate `7155cbe31`; the same on its parent): `func F(a
[len(F([3]int{}))]int) [3]int` is "undefined: F", where its `.bn` twin compiles: F, named in its own signature by a
`len` head that needs only its result type, is undefined while its signature is resolved (bniFuncOnDemand), as G is
in the first bullet.

The same with no constant (found 2026-12-07, work-7, a review of the `.bni` variable read-ahead change; on
main before it too): a `.bni` cycle through a `len` head adds "array length must be a constant integer" for
each type in it -- `type T [len(U{})]int8; type U [len(T{})]int8` is three errors, `type T [len(A)]int8; var A
[len(T{})]int8` two, the "cyclic type definition involving `T`" and one length error -- where the same cycle in a
`.bn`, and the `sizeof` form in a `.bni`, report the cycle once.  TestBniVarLenHeadCycle (check) pins only that
the cycle is reported.

The alias form (found 2026-12-07, temp-5, a review of the len head chain change): in a `.bni`, `type S = [K]int`
with `const K = len(S{})` is "array length must be a constant integer" at S's length and "constant definition cycle
involving `K`", where the `.bn` reports the cycle alone (before that change both panicked).

So does a function's result (found 2026-12-07, temp-5, a review of the len head chain change's head forms): in a
`.bni`, `func F() [C]int8` with `const C = len(F())` is "array length must be a constant integer" at F's result and
"constant definition cycle involving `C`", where the `.bn` reports the cycle alone.

### The wording for a bare generic used as a value depends on where the generic is declared — 🔴 OPEN, NEEDS DECISION (minor: one mistake, two wordings; found 2026-12-07, work-7, review of the bare qualified generic fix)

Used with no type arguments as a value, a generic the program itself declares (`x := Box`), or one of a package
with no .bni (`x := nb.Box`), is "Box is a type, not a value" ("G is an interface, not a value"); one a
package's .bni declares (`x := wb.Box`, since the bare qualified generic fix) and an expose's marker (`fw.Box`,
conformance 1053_expose_generic_value_reject) are "generic type used without type arguments" ("generic interface
..."), as every kind is in a type position.  Decision: which wording a bare generic used as a value gets.  Either
fix is small: the `member == nil` and marker branches of checkSelectorExpr (check/check_expr_access.bn), or
notAValue for a generic's placeholder; the chosen wording's tests (1053, TestCheckBareQualifiedGenericBniRejected,
TestCheckBareExposedGenericIfaceKind, or the notAValue ones) then cover all four.

## Performance

One umbrella for all perf work. **How to measure — run the benchmarks; never
quote numbers from this file (they go stale):**

- **Native↔LLVM code-quality gap:** `perf/native-vs-llvm.sh` — the canonical
  ratio (same tree, same work: native-built vs llvm-built bnc self-compiling
  cmd/bnc). Figures quoted in pre-2026-09-04 notes were a different,
  throughput-contaminated metric — not comparable.
- **Native↔LLVM gap on the benchmark suite:** `scripts/native-vs-llvm.sh` in
  github.com/binate/benchmarks (`e47d9dd`) — builds each benchmark with both
  backends, cross-checks output, times USER CPU in interleaved, order-alternating
  rounds; `--self native|llvm` gives the A/A noise floor. Use
  `BINATE_BUNDLE=<dir>` to measure a toolchain built from `main`.
- **VM execution:** `perf/001_fib.bn` (builder-comp-int) and `perf/self.sh`
  `bni_runs_hello` / `bni_runs_bni_hello`.
- **Compile speed:** `perf/self.sh bnc_compiles_bnc`; always compare **USER
  CPU time**, not wall-clock (concurrent-worker noise has hidden real wins).
- **GOTCHA (has wasted time):** `perf/native-vs-llvm.sh` builds
  `--backend native` = the **host** backend — on an arm64 box it cannot see
  x64/arm32 codegen changes (a revert looks "neutral"). Measure non-host
  backends by static instruction/reload counting on a `--target` build, or on
  real hardware/CI.

### Inliner, two VM-only gaps: a stack check whose call moved to the next block is dropped, and an inlined dtor leaves its cleanup context — 🔴 OPEN (minor: reachable only with the VM's inlining on, `bni -finline`, and not at the default threshold; found 2026-12-07, work-3's review of the inliner's bare-name lookup; by reading; pre-existing)

- `dropOrphanedStackChecks` / `stackCheckOrphaned` (`iropt/inline_calls.bn`) take a stack check as orphaned when
  no call of its callee follows it in its block.  genCall can put an argument's `__copy_<T>` call between a check
  and its call; if that copy is inlined as a multi-block callee, the block splits, the call moves to the next
  block, and the live check is dropped.  Today the default threshold (15) keeps every multi-block helper out.
  Fix: follow the split (scan into the continuation block the inliner made), or pair checks with calls by
  instruction rather than by name, with a test inlining a multi-block copy between a check and its call.
  Notes (2026-12-07, work-3, considered for a self-drive batch, not started): "follow the split" cannot be a linear
  scan -- the split block jumps into the inlined body, which reaches the continuation only through its returns;
  pairing at inline time (the nearest same-callee check before the call) misses a check an earlier split already
  separated from its call, and the checks inside bodies cloned in by transitive inlining.  A pairing recorded once
  per function before inlining, carried through clones and splits (call -> its check), would cover both; moving
  the check past the copy instead would change what its fault pad releases.
- The inliner ignores `Func.RunsAsCleanup` (`ir.bni`), so a generated copy or dtor inlined into an ordinary
  function no longer runs at the VM's cleanup depth (`stackLimit(vm, depth)` gives cleanup code its reserve).
  Nested helper calls still push their own cleanup frames, so only the inlined body's own ops lose the reserve.
  Decide whether an inlined `RunsAsCleanup` body should keep the reserve (mark the spliced ops) or whether such
  callees should not be inlined in the VM; then a test of an inlined dtor's stack-overflow behavior under
  `-finline`.

### IR-level optimizations for large-aggregate copies — shared by every backend — 🟡 IN PROGRESS (raised 2026-09-30, work-1; user decision: "This and other optimizations are what we need"; claimed 2026-09-30, work-1)

The LLVM backend now carries a large aggregate (more than 16 scalar leaves) as memory and copies it with
rt.MemCopy / rt.MemZero (plan-llvm-bulk-aggregate-values.md), and the native backends copy aggregates too, so
the copies the IR asks for are all executed — nothing downstream removes them (clang can't see through
rt.MemCopy on bare metal, and the native backends run the IR's loads / stores as written).  Reviews of that
work found these patterns in -O2 IR; each is an IR-level (iropt) transform so native benefits equally.
Field reads of a whole load, dead aggregate stores, zero-fill-then-overwrite and dead values are done (see
claude-todo-done.md and plan-aggregate-copy-opts.md); still open:
- Copy chains: a value copied into a temporary only to be copied again.  Re-measured 2026-10-13 with bnc's
  experimental `--x-copy-stats` (`ddd1e1f4c`; table in plan-aggregate-copy-opts.md D): cmd/bnc native aa64
  makes 51,482 aggregate copies (3.4 MB static), 5,399 of them chains (604 KB: a load's own copy stored 3,187,
  passed to a call 1,258, returned 954); call results stored whole 9,700 (600 KB); loads copied and then
  passed to a call 5,832 (665 KB).  Two rows suggest a missed in-place read, to check: 2,650 copied loads of
  exactly 32 bytes with "one other use", and 1,553 copied loads read only by extracts (S-extract's shape).
  User order (2026-10-13): this entry's `var x Big = *p` (the OP_ALLOC between the load and the store keeps
  the load copied) and then copy propagation for `var y = x` (copyThen) come after the CRITICAL 32-bit-host
  entry and the MAJORs.  `var x Big = *p` is done (binate `c97a72eb7`, plan D5); copy propagation for `var y =
  x` is done (binate `25c8a5f6d`, plan D6: copyThen 1c -> 0).
- plan-aggregate-copy-opts.md D1-D4 are done (D1 `dfde1e73a` / `e62af60cf` / `dfce07941` / `35a7a4f3b` /
  `2e5cec867`; D2 `9fe09deb6` / `3c18f42d4`; D3 `69d6dcf57`, its native follow-up `d304bed5f`; D4
  `11375988e`; managed results' moves `d7f5734a2`; fault pads left out of NoZeroInit and every emit-time
  analysis `04930fe7e` / `27728fce5`).  The D table, re-measured 2026-10-12 (plan-aggregate-copy-opts.md D),
  leaves two causes: (1) a large load from an unknown source (`return *p`, `h.b = *p`) copies into a
  private region first — AggLoadElidable's S-adjacent rule stops at 16 bytes for overlap's sake; a return
  into the caller's (noalias) buffer cannot overlap, a store needs an overlap-safe large copy.  The return
  case is done (`45e8b6537`), and so is the store case (`0bf631ebd`, `0d0a2d966`, `987685d08`): a load stored
  whole reads its source in place at any size, the store copying as memmove does (claude-todo-done.md); `h.b =
  *p` is 2c on both backends, its minimum.  (2) SROA's copy-out split of a struct
  only copied whole — done (`dc0df663a`); a struct whose field is also read on its own (`t := x.n; var y = x`)
  copies once too (`f37af4e28`, `f85ed73b1`).  Measured with perf/agg-copy-table.sh (`2e852d3be`).  Their
  prerequisite D1 (by-value aggregates the platform C way, callees using their incoming bytes in place) is
  done (claude-todo-done.md; done/plan-c-abi-large-aggregates.md).
User direction (2026-09-30): the native backends are co-equal, so fixes must let native make the same
optimizations — do them in the IR, not only by handing LLVM an intrinsic.  (On hosted targets the LLVM
backend separately switches its bulk copies to llvm.memcpy / llvm.memset so clang can optimize them — a
regression fix, not a substitute for this entry.)
Measure per explorations/perf-optimization-guide.md.

### LLVM backend: a store of a large aggregate value is split into one store per element — code size grows with N — 🔴 OPEN (found 2026-09-28, work-6, review of the range-loop operand change; re-scoped 2026-10-06, work-3)

Originally: copying or releasing an array of managed elements was emitted unrolled, one sequence per
element (`var tmp [8000]@Box` took a native binary from 169 KB to 466 KB).  The retains / releases are loops
(the `__copy_arrN_…` / `__dtor_arrN_…` helpers), and the native backends now copy and zero-fill a large
aggregate with a loop (binate `01ee02873` arm32, `2fd5685fc` aarch64, `f6b4cc81a` x64): checked 2026-10-06,
`[8000]@Box` copied and ranged over three times gives 170 KB native, the same as `[8]@Box`.

What remains is LLVM-only: the same program is 522 KB on LLVM (142 KB for `[8]@Box`), because
`emitAggregateStoreFromSSAInstr` (`codegen/emit_copy_ssa.bn`) writes an aggregate SSA value (an OP_LOAD of
the whole array) to memory with one `extractvalue` + GEP + `store` per leaf: 8000 of each in `main` for one
copy (and for the zero-value construction `memset` + `load` + split store).  It is split that way to avoid
`store <T>` (LLVM's ARM EABI lowering may call `__aeabi_memcpy`), and `extractvalue` takes only constant
indices, so the split cannot be a loop while the value is an SSA aggregate.  Fix options: lower a large
aggregate OP_LOAD to an alloca'd copy made with a loop (the value then lives by address, as on native),
which every consumer of an aggregate value must then accept; or copy OP_LOAD→OP_STORE pairs pointer to
pointer when nothing writes memory between them.  Related: "LLVM backend: whole-aggregate load / store left
in sret returns …".  Unclaimed 2026-10-06 (work-3): a refactor of how the LLVM backend holds aggregate
values, not a self-contained fix.

### Standing: decide each new IR pass's VM membership in [vm-pass-set.md](vm-pass-set.md)

The bytecode VM runs a fixed pass set (`iropt.VMOptConfig`, pass_config.bn); a new pass is off for
the VM until measured. When adding or materially changing a pass, run `perf/vm-pass-costs.py`, add
its row to the living doc [vm-pass-set.md](vm-pass-set.md), and record the decision there.

### Cross-language benchmark suite (github.com/binate/benchmarks) — 🟢 in-flight

Repo scaffolded; harness + first benchmark (spectral-norm) landed. Measures
Binate — both the native and LLVM backends of the same source — against
C/C++/Rust/Go/Java/Python on shared problems, so it feeds the native↔LLVM gap
work below. Added as the workspace's `benchmarks/` submodule. Plan and benchmark
list: `plan-benchmarks.md`. Direction: add benchmarks a couple at a time.

### Native codegen quality — closing the native↔LLVM gap — 🔵 OPEN

**x64 suite baseline (2026-09-24, host x86-64 Linux — a 4-vCPU Firecracker VM, Xeon @ 2.1GHz,
no PMU so no instruction counts).** bnc built from binate `main` `abb168186`; benchmarks `e47d9dd`
`scripts/native-vs-llvm.sh`, 21 interleaved order-alternating rounds, USER CPU, native `-O2` vs
llvm `-O2 --cflag -O2` (clang 18.1.3). fasta/mandelbrot run at raised N (canonical is ~1ms/60ms;
mandelbrot at canonical N=1000 gives 4.05×, fasta has no usable ratio). A/A noise = worst
|A/A best ratio − 1| over `--self native` and `--self llvm` (11 rounds each): host contention swings
same-binary user time up to ~27% run to run, so best-of-N matters.

| benchmark | N | llvm best | native best | native/llvm best | median | A/A noise |
|---|---|---|---|---|---|---|
| binary-trees | 16 | 0.786 | 1.240 | 1.58 | 1.48 | ±2% |
| fannkuch-redux | 11 | 2.215 | 5.696 | 2.57 | 2.47 | ±8% |
| fasta | 2500000 | 0.468 | 1.233 | 2.63 | 2.49 | ±3% |
| mandelbrot | 4000 | 0.857 | 3.641 | 4.25 | 4.04 | ±4% |
| n-body | 5000000 | 5.098 | 17.435 | 3.42 | 3.26 | ±1% |
| record-churn | 8000 | 0.106 | 1.287 | 12.11 | 11.27 | ±7% |
| richards | 10000 | 0.921 | 1.611 | 1.75 | 1.68 | ±6% |
| spectral-norm | 5500 | 1.348 | 9.455 | 7.01 | 6.84 | ±5% |
| geomean | | | | 3.51 | 3.34 | |

Paired per-round ratios agree (e.g. n-body median 3.26, IQR 3.24–3.34); user+sys best-ratio geomean
3.44. Note the x64 numbers are NOT comparable with the aa64 figures recorded elsewhere in this
section (different arch and box): record-churn is 12× on x64 vs 4.75× last recorded on aa64, and
fannkuch 2.57× vs ~1.37× — a hint that some aa64-first scalar work has not reached x64 (to be
confirmed by disassembly, not assumed).


Worked example with prioritized backend steps: `plan-native-fannkuch-gap.md`
(fannkuch-redux ~3.2× native/llvm; root cause is machine-level codegen — spill-
everything lowering, no CSE/peephole/scaled-addressing/BCE — not the IR passes).

The lens is **"does it close the gap?"**, not "is it hot?" — most hot buckets
run in BOTH builds and leave the ratio unchanged. **Verified attribution
(2026-09-08, native `-O2` self-compile of cmd/bnc, host aarch64, main
`9fa1a37ff`): native/llvm wall-clock ≈ 4.19×; N/L instructions 2.51×, memory
ops 3.23×, calls 1.12×.** An adversarial per-hot-function disassembly pass split
the *active* codegen gap (excluding a ~33%-of-runtime shared floor — `rt.MemZero`
is byte-identical N vs L, plus malloc/dyld/kernel/irreducible dataflow) as
**~53% aggregate-copy, ~45% scalar spill/reload, ~1–2% vectorization**. Ranked
levers (this REPLACES the earlier ranking; see the plan-native-regalloc META
CORRECTION 2026-09-08):

1. **Aggregate scalar-replacement (SROA) + copy-propagation — THE biggest
   lever (~53% of the gap) — ✅ DONE (2026-09-18).** The full SROA line landed and
   is validated (Phase 0 eligibility, Phase 1 non-managed, Phase 2 managed
   slices/structs, increments 1 & 2, SROA-to-a-fixpoint, field-broadening,
   call-result stores, nested-aggregate fields).  The compiler's DOMINANT slice type
   `@[]@T` now scalar-replaces as both locals and struct fields, and nested managed
   structs compose.  Full arc + commits + validation: see the **"SROA line COMPLETE"**
   capstone in claude-todo-done.md.  **Post-SROA re-measurement (2026-09-20, work-3
   @ `903349e51`, `perf/native-vs-llvm.sh` cmd/bnc self-compile, host aarch64):
   native/LLVM ≈ 2.65× median / 2.73× best (N median 15.51s, L 5.85s; 7 rounds,
   within-arm spread ~±10% on a loaded box, but best- and median-ratios agree to
   3%).**  NOT a clean delta vs the pre-SROA 2.89× — that figure was WALL CLOCK,
   whereas the driver now measures USER CPU (`903349e51`), so the metric changed
   underneath it; treat 2.65× as the first user-CPU baseline, not a "2.89→2.65"
   move.  Same ballpark, consistent with the narrowing from the landed
   regalloc/SROA/refcount work.  The native backend still does ~2.6× the CPU work
   of clang `-O2` on this workload — the gap left to close.
2. **Register-allocation quality (scalar spill/reload) — ~45% of the gap.**
   🟢 spill-cost eviction (increment 1) LANDED `fb215bf79` (2026-09-17,
   work-4/temp-4); further regalloc levers open.  The landed allocator is
   whole-interval linear-scan, callee-saved homes only (~10 regs); it used to
   spill the NEWCOMER when the pool was exhausted, so a hot value round-tripped
   the stack under pressure where clang keeps it in registers (e.g.
   `livenessFixpoint` reloaded its receiver from `[sp]` on every field access).
   The two SHELVED Stage-5 refinements (caller-saved homes, copy coalescing) were
   the wrong knobs.  **Spill-cost eviction (LANDED):** when the pool is exhausted
   the scan now evicts the cheapest active (by static def+use count) if it is
   cheaper than the newcomer, keeping hot values in registers.  Measured: native
   aa64 self-compile median 18.45s → 16.03s, native/LLVM ratio 3.86× → 3.34×
   (~13% faster; LLVM unchanged).  Validated on all three native backends
   (aa64/arm32-linux/x64_darwin) + unit tests + clean adversarial review.
   **Increment 2 — loop-depth weighting — 🟢 LANDED `c82f31b6d` (2026-09-18):** each
   def/use in the spill cost is weighted by ~10^(block loop depth) via the new
   `ir.ComputeLoopDepths`, so a value used once inside a hot loop beats a
   straight-line value with a higher raw count.  DISASSEMBLY-confirmed ~3.7×
   (0.63s→0.17s) on a high-register-pressure loop (the loop's accumulator+counter
   stay in registers instead of reloading ~10×/iteration); neutral on the compiler
   self-compile (not a loop-heavy workload).  Validated 3 native modes 3037/3037/3256,
   0 fail.  (Note: an initial benchmark wrongly read "neutral" because it timed
   -O0 binaries where the regalloc never runs — always benchmark at -O2 and
   disassemble to confirm the allocation changed.)  **Open next levers:** share the
   `ComputeDom`/CFG build between liveness and loop-depth (perf, not correctness —
   currently two CFG traversals per AllocateRegisters); interval splitting; more
   homes; and closing the COMPILER's own remaining spill gap.  **Compiler-gap
   diagnosis (2026-09-18, disassembly of livenessFixpoint native vs LLVM):** native
   stores scalars to the stack ~30× more (153 vs 5) — it homes only 10 values
   (callee-saved; `CallerSaved` EMPTY) vs LLVM's ~27-register file; plus a large
   aggregate/slice-header-copy component (SROA, work-1).
   ✅ LANDED — **caller-saved homes in the ARG BANK X0–X7 via parallel-move
   (Stage 5d)** (`4eed9523a`, with the `spansClobber` fix `348cb15aa` and cleanups `9099f9c0a`).
   **UPDATE 2026-09-19:** arg-bank homes committed (`temp-4` `6bf481432`, rebased onto
   current main incl. the guards refactor + the DivCheck/BoundsCheck parallel-move port).
   The native self-compile hang that blocked it was **root-caused + FIXED** — it was a
   register-allocator bug in `spansClobber`, NOT a runtime UAF / emitRefDec issue (the
   earlier hypothesis was wrong): a live-in parameter whose block OPENS with a call had its
   range Start == the clobber position, so the birth guard `p <= Start` misclassified it as
   non-spanning and homed it in caller-saved X7, which the call destroyed (confirmed in
   `irdata.DataZero`: `n` in X7 across `rt.Alloc`, garbage `t.Width` → multi-GB
   `Assembler.Fill`).  Fix keys the birth test on `DefPos` not `Start` — **LANDED on main `348cb15aa`**
   (independent of the arg-bank commit, inert on main; adversarial review confirmed correct).  Verified: native self-compile
   completes ~10s + gen3→gen4 fixpoint; native aa64 conformance 3040/0; allocator unit tests
   + new regression pass; `DataZero` `n` now callee-saved (X28), disasm-confirmed.
   **BOTH Stage 5d commits LANDED on main:** the spansClobber fix (`348cb15aa`) and the arg-bank
   homes (`4eed9523a`).  The arg-bank marshalling got its own independent adversarial review
   (parallel moves at all call/return/refdec/guard sites, spill-then-reload param landing,
   X16/X17 cycle-temp freedom, PlanParallelMove) — **confirmed correct, no miscompiles**; native
   aa64 conformance 3040/0 on the final tree; native/aarch64 + native/common unit-test smoke
   green.  **Ratio MEASURED** (controlled before/after, `perf/native-vs-llvm.sh` cmd/bnc
   self-compile): arg-bank homes narrow native↔LLVM **3.10×→2.89× median** (native 9.52s→8.84s;
   LLVM unchanged 3.07→3.05s) — a real but modest narrowing (spill is only part of the gap).
   **Cleanups LANDED** (`9099f9c0a`): removed the dead arg-bank spill/reload
   in `emitCallFuncValue`/`emitCallIfaceMethod` (func-values/iface-values are aggregates → never
   homed), added the two-disjoint-cycles `parallel_move_test.bn` case.  REMAINING: **interval
   splitting** — see the dedicated claimed item below.  (Measured floors killed the
   X9–X15-static-partition idea: it caps at ~2–3 homes / ~15% because X9–X15 is also the
   scratch pool.  The lever is the idle arg bank X0–X7 as caller-saved homes → ~18 homes,
   ~40% of the spill cost — "Stage 5a done right": keep the X0–X7 homes 5a had, but marshal
   correctly via spill-then-reload param landing + a parallel-move at call sites, instead of
   un-homing every call operand the way 5a did.)  **The earlier "caller-saved homes is the WRONG lever / spilled values
   are call-spanning" RESULT (2026-09-18) was WRONG — it overgeneralized from ~30
   loop-invariants in ONE function.**  Instrumented the allocator to dump, per function,
   every spilled value split by spans-a-call vs not, loop-weighted, over the whole
   self-compile (6114 funcs, 371K values): **83% of spilled values and 75% of the
   loop-weighted spill cost are NON-call-spanning** (spilled only because the 10
   callee-saved homes are exhausted).  livenessFixpoint itself is 89% non-spanning spill
   cost (cns=127087 vs cs=15134; 137 of 156 spills non-spanning); every top-15 hot
   function is cns-dominated.  Reconciled vs disassembly (homes 99/255 yet 123 real
   stores) — the within-block cache is NOT hiding it.  **Why Stage 5a (`69d650f41`) still
   measured neutral: it homed in the X0–X7 ARG BANK and had to un-home every call operand
   (they marshal into X0–X7) → in call-heavy code most non-spanning values reverted to
   spilling.  Wrong pool.**  X9–X15 (7 regs, never used for arg passing) survive arg setup
   and need NO operand un-homing and NO param-permutation fix — strictly better than 5a.
   The one cost is partitioning X9–X15 between homes and the transient scratch/reload pool;
   the home count N is being picked from the measured scratch high-water (safe: too-few
   scratch loudly panics at compile time, never miscompiles, since home/scratch stay
   disjoint).  Targets ~75% of the spill cost and builds the caller-saved-pool + scratch
   partition that interval splitting needs anyway.  **INTERVAL SPLITTING is deferred to the
   FOLLOW-UP** (🔵 the remaining ~25%, genuinely call-spanning values; the landed
   range-list interval is its foundation).  SROA is DONE (652→555 instrs, 58→24 aggregate
   copies on livenessFixpoint) and did NOT move the self-compile ratio (3.38× vs inc1's
   3.34×).  See plan-native-regalloc.md "Stage 5d — caller-saved homes (X9–X15)".
2b. **Interval splitting (option B) — TRIED THOROUGHLY, ~3.5% REGRESSION, DO NOT LAND (2026-09-19, work-4).**
   Implemented caller-saved home + per-call save/restore for spanning values, then fixed every
   issue digging surfaced: (a) RefDec save/restore moved to its SLOW path (fast path pays nothing);
   (b) RefDec weight-0 in the cost model; the `SplitSpanningHomes` flag (which also caught + gated a
   real arm32 cross-arch MISCOMPILE the shared allocator change would have caused — arm32 has
   caller-saved R0..R3 and no save/restore machinery); and a reload-aware cost gate (compare
   2*SpanWeight against `ReloadBenefit` = cache-modeled reloads avoided, NOT the def+use spillCost).
   Correct throughout (native aa64 self-compiles + gen3 fixpoint; allocator unit tests + gate test).
   VERDICT via the noise-immune metric — INSTRUCTIONS RETIRED (`/usr/bin/time -l`; wall-clock and
   user-CPU-seconds were unusable on the loaded shared box): option B executes **+3.3–3.6% MORE
   instructions** to compile cmd/bnc (194.1B vs 187.3B, reproducible).  Root cause: the reload-aware
   gate barely moved the allocation (homed values are ~single-use-per-segment, ReloadBenefit ≈
   spillCost — the retention cache already had the easy reloads), and the save/restore overhead
   (esp. the RefDec slow path, executed OFTEN in a refcounting language) exceeds the reloads a home
   avoids.  A stricter gate can only approach neutral, never a win.  **Interval splitting of this
   form does not pay off for Binate — THIRD confirmation that register spill is not the remaining
   gap term.**  Kept on branch `optB-regression` (NOT landed).  The gap now lives in **instruction
   selection** and the **aggregate/slice-header copy path**; those are the levers, if the gap is
   pursued further.  (Perf-methodology note: on this shared box use instructions-retired, not time.)
3. **Inliner threshold tuning — POSTPONED; revisit AFTER SROA/regalloc.** 🔵 NOT ASSIGNED
   The `--inline-threshold` flag is landed (`3022706ce`) so the value is
   runtime-settable without recompiling the compiler. A drift-controlled
   interleaved benchmark (build bnc with its OWN code inlined at threshold X;
   then time it compiling cmd/bnc at a FIXED threshold 15) showed raising the
   threshold makes native-compiled code MONOTONICALLY SLOWER and bigger — thr 30
   0.95×, 60 0.89×, 120 0.82×, 200 0.81×; size 1.0×→1.9×. On native, inlining is
   currently a NET NEGATIVE: native's per-function codegen deficit (aggregate-copy
   + spill traffic — the SROA/regalloc problem) scales with function size, so
   bigger inlined bodies cost more. This CORRECTS the earlier "inlining gates
   SROA/regalloc" framing — inlining is DOWNSTREAM of them, not a prerequisite:
   raising the threshold only becomes a win once SROA + register allocation make
   merged bodies cheap on native (as they already are on clang — which is why
   inlining helps LLVM and WIDENED the native↔LLVM ratio). Default stays 15: the low region is FLAT — an interleaved sweep of
   12/15/20/25 found them within noise (medians 21.0/21.0/21.2/20.7s; sizes
   ~10.3-10.7MB), so nothing nearby beats 15, and degradation only starts ~30+
   (30 → 0.95×). So 15 is a reasonable default; thorough re-tuning should WAIT
   until the SROA/regalloc work lands (it changes the whole curve). The hot tiny leaves clang inlines away
   (charsEqual/streq/FnEq/LiveInterval.Start/symHash — ~600 profile samples) are
   real, but the fix is native's codegen quality, not a blanket threshold.
   Threshold-gated test debt to pay IF/when raising (the -O1-only inline paths
   have no conformance lane): (i) a non-dtor managed-aggregate result live at a
   CALLER fault via a multi-block merge-slot callee; (ii) a managed multi-value
   live across a fault; (iii) `return f()` passthrough.
4. **NOT vectorization (corrects the prior "it's clang's vectorization"
   conclusion).** clang emits ZERO compute-vector ops (no `add.4s`/`cmeq`/
   `uminv`); its ~35K q-register instructions are wide aggregate copies /
   zero-init in COLD functions, none in the hot path — ~1–2% of the gap. SIMD
   byte/word compares (`plan-native-vectorization.md`) are therefore a
   low-value lever, not the residual the regalloc plan gave up on.
5. **Codegen defects found during the attribution (file/fix independently):**
   `LiveInterval.Start` (a borrow getter) emits receiver RefInc/RefDec +
   `rt.ZeroRefDestroy`; `mul rd,i,#1` (index×1) not strength-reduced; a double
   `OP_BOUNDS_CHECK` on one access.
6. **Smaller / speculative:** float register allocation (float scalars are
   non-allocatable today — distinct mechanism); home function params (landing
   code correct but effectively dead — a param still reloads per use); arm32
   int64-in-registers; reclaim x64 RCX/RDX (clobber-modeled); rt.ShiftCheck
   cost (minor).

(Within-block retention + dead-store elimination are COMPLETE on all three
backends — aarch64's barrier unified to the safe-by-default allowlist in
`501b2d9eb`; done log. The native -O1/-O2 startup hang that blocked -O1+
measurement is fixed, `181ff6807`.)

### native FP-register homes — follow-ups — 🔵 OPEN (all three arch ports DONE; see done/plan-native-fp-register-homes.md)

Float SSA values home in FP registers on all three native backends (aarch64 D8..D15 + D18..D31,
x64 XMM8..13, arm32 hard-float D8..D15 including f32 S-views).  The ports and the finished
follow-ups are in claude-todo-done.md ("native FP-register homes (aarch64)" and "native
FP-register homes — x64 + arm32 ports and follow-ups").  The mandelbrot loop-carried-float slot
traffic once listed here as an "FP register pressure" item was unpromoted float locals, fixed by binate
`f6c82064d` (done log: "Float locals promoted to SSA").  Remaining follow-ups (each re-checked against
main `01b5a0091`, 2026-10-12):

- **arm32: fold int64/uint64 struct-field addressing** — 🔵 OPEN (a 2026-09-26 claim, work-5, released
  2026-10-12: no code was written; the design below stands).  Still true on main: FusableFieldGeps
  rejects a field wider than the word unless `allowFloat` admits it as a float64
  (TestFusableFieldInt64Arm32NotFused pins that).  The 64-bit fused field path (emitFusedFieldLoad64/Store64) is type-agnostic;
  the analysis still excludes int64 on a 32-bit target.  Minimal adversarial review (2 lenses):
  fold, no miscompile found (prototype: full native arm32 suites green at -O0/-O2); ~500 fewer
  instructions at -O2 across 16 packages; one function +1 (an int64 load is a retention barrier, so a
  dirty unhomed base can get a store+reload — a retention tweak is a separate tuning item).  User
  chose API (b): a separate default-off `allowPair` parameter to FusableFieldGeps plus ONE shared
  two-word-scalar classifier in common that arm32's isPair64Typ routing also uses (also bounds wide
  scalars on 64-bit targets).  Also: compute an alloca 64-bit field's IP address once past 4095
  (today each word re-materializes it — also affects soft-float float64 and plain int64 locals); flip
  TestFusableFieldInt64Arm32NotFused; add int64 emitter unit tests + a conformance test (int64 struct
  fields are thin in conformance).
- **x64 + arm32: fold element-GEP addressing** — 🔵 OPEN.  Only aarch64 folds an element GEP into a
  scaled register-offset load/store (FusableElemGeps, 4- and 8-byte scalar elements; no x64 or arm32
  caller); x64 (SIB `[base+idx*4/8]`) and arm32 (`ldr rd,[rn,rm,lsl #2]`) materialize every such
  address.  x64's `df75b805a` changed only how a non-SIB element size scales; it does not fold.  The
  n-body example once given here (`bodies[i].x` recomputing `mov r5,#56; mul; add` per access) is
  NOT a case this fold covers — a 56-byte element; that repetition is a separate matter (iropt has no
  CSE pass to share the element address).
- **arm32: callee-saved GP homes** — 🔵 OPEN.  arm32 homes are caller-saved R0..R3 only, so a value
  live across a call (e.g. n-body's loop indices across `Sqrt`) can't be homed and is spilled.
  Unchanged on main: `arm32AllocatablePool` is R0..R3 and CalleeSaved is empty, because R4..R10 —
  the callee-saved bank — is also the ONLY scratch pool.  Homing there means partitioning it; the
  aarch64 X9–X15 study found such a partition capped at ~2–3 homes, so measure arm32's scratch
  high-water first.
- **CSE float constants** — 🔵 OPEN.  Each float literal is its own OP_CONST_FLOAT, so equal
  constants take separate homes or slots: mandelbrot's `main` has 2.0 three times, 4.0 twice and 0.0
  four times.  Re-checked after float promotion (binate `f6c82064d`): the inner loop is now all registers,
  but the after-loop `Tr + Ti <= 4.0` still re-materializes its 4.0 from a GP slot (`ldr x9,[sp,#0x310];
  fmov d17,x9; fcmp`) while the loop condition's 4.0 sits in d14.  iropt has no CSE pass.

### native↔LLVM gap round 2 — richards/fannkuch next levers (see plan-native-codegen-gaps-round2.md) — 🔵 OPEN

Six tracks from re-profiling richards (1.57×) + fannkuch (1.68×) on current main after round 1
landed. Several are SHARED (help both + array/refcount code broadly). All non-FP (FP-scalar
homes are a separate item). Do NOT propose the refuted levers (raise inline threshold; home more
values / interval splitting). Claim by flipping to 🟡 IN PROGRESS (`work-N/session`). Measure the
native/llvm ratio on the named benchmark before/after. Full evidence: `plan-native-codegen-gaps-round2.md`.

- **T1 — refcount header via `LDUR`/`STUR [ptr,#-16]` — ✅ DONE (611a34f1d), see done log.**
- **T3 — condition/compare-branch lowering: `cmp/tst #imm`, flag-branch fusion (no `cset`), `ccmp` for
  `&&`/`||` — ✅ DONE (work-4), ccmp DECLINED. SHARED (richards+fannkuch).** Flag-branch fusion +
  immediate-cmp/const-fold landed on ALL THREE backends; aa64 `tst`-fold landed; fold analyses extracted
  to `pkg/binate/native/fold`. `ccmp` (Inc 3b) declined as high-effort/low-gain (cross-block CFG merge,
  ~≤0.3% pattern — see Inc 3b recon below). aa64 measured: fusion richards −2.8% / fannkuch −4.7% /
  binary-trees −1.0%; const-fold +richards −0.8% / fannkuch −1.6%; tst-fold +richards −0.61%.
  Executing in increments:
    - **Inc 1 — aa64 flag-branch fusion (drop `cset`+`cbnz` → `b.cond`). LANDED `b621dfc8d`.**
      `BranchFusedCmps` (backend-neutral, native/common) flags a single-use integer compare whose sole
      use is the immediately-following branch; aa64 emits CMP-only + `b.cond`, leaves it unhomed.
      Controlled same-base A/B (instructions retired, byte-identical outputs): richards −2.8%, fannkuch
      −4.7%, binary-trees −1.0%, fasta flat. Adversarial review clean; sampled -O2 native aa64
      conformance 568/0.
    - **Inc 2 — aa64 immediate `cmp #imm`/`cmn` + eliminate the folded constant — LANDED `c899204fb`.**
      `ImmFoldableConsts` (backend-neutral, native/common, parameterized by immediate range) flags a
      const used only as compare-RHS in range; aa64 skip-emits + unhomes it and rides it in the CMP/CMN
      immediate. Removes the STATE_* const materialization/spill (`classify`'s guard is now `ldr; cmp
      x7,#0xa; b.lt` — no dead mov). Controlled A/B (const-fold on top of fusion): richards −0.8%,
      fannkuch −1.6%, byte-identical. Adversarial review clean (7 vectors); sampled -O2 native aa64
      conformance 570/0. (Split `aarch64RetentionSafe` → `aarch64_retention.bn` for the 500-line cap.)
    - **Inc 2 x64/arm32 const-fold port — LANDED `5a47de6ed`.** Reused the parameterized
      `ImmFoldableConsts`: x64 folds 0..2^31-1 / -2^31..-1 into `cmp r64, imm32` (sign-extended); arm32
      folds 0..255 / -255..-1 into `cmp/cmn #imm` (rotation-0 modified immediate, conservative subset).
      Adversarial review clean (incl. the arm32 int64 no-fold-path confirmed harmless — emitInstr64
      intercepts int64 consts); x64 (Rosetta) 321/0, arm32 baremetal (QEMU) 316/0.
    - **fold-package extraction — LANDED `fbeee9123`.** native/common.bni hit the 1000-line .bni cap (a
      .bni is single-file-per-package, can't be split like .bn), so the branch/compare fold analyses
      moved to a new `pkg/binate/native/fold` package (pure refactor; common.bni 992→977, headroom for
      the fold flags). The GEP-fuse analyses stayed in common (concurrent T2 owner).
    - **Inc 3a — `tst` fold (`(a & b) == 0`/`!= 0` → single `TST`, aa64) — LANDED `5239f0b9a`.**
      `TstFoldableAnds` (native/fold); emitBinop emits TST in place of the AND, emitCompare reads Z,
      AND left unhomed. Adversarial review clean (6 vectors, incl. sub-word 64-bit-TST correctness);
      sampled -O2 native aa64 conformance 570/0. Controlled A/B: richards −0.61%, fannkuch flat.
      (Necessitated splitting aa64 compare lowering to `aarch64_compare.bn`; a concurrent worker did the
      identical split, so the landing rebase collided and was re-applied onto their structure.)
    - **Inc 3b — `ccmp` for short-circuit `&&`/`||` — DECLINED (2026-09-21, user call).** Recon: NOT a peephole —
      `&&`/`||` lower to SEPARATE blocks (block0 fuses `cmp; b.cond then` then falls through to block1
      which computes the 2nd cond as a boolean + branches in a 3rd block). ccmp requires a CROSS-BLOCK
      CFG merge (collapse 2-3 blocks → `cmp; ccmp; b.cond`) + a new Ccmp encoder + nzcv-immediate
      computation, and interacts with tst/const-fold (the 2nd cond may be a tst ccmp can't express).
      High effort, rare pattern (richards had ~1), likely ≤0.3% — the plan's smallest-gain lever.
    - **x64 port — LANDED `3b83fafc5`.** Reused `BranchFusedCmps`; fused `Setcc`+`Movzx`+`Test`/`Jcc` →
      `Jcc` on the CMP flags (x64 `condForOp` already existed). Adversarial review clean; sampled -O2 x64
      native conformance 321/0 (under Rosetta); unit test pins "no SETcc when fused". (64-bit: int64 =
      single CMP, safe.)
    - **arm32 port — LANDED `f4e919464`.** Same fusion, plus a `wordBytes` parameter on `BranchFusedCmps`
      excluding operands wider than the target word: on ILP32 an int64 compare is a multi-word
      `emitCompare64` sequence (no single flag state) that would miscompile if fused, so wordBytes=4
      excludes it (aa64/x64 pass 8 → int64 still fuses, no behavior change). Split `arm32RetentionSafe`
      out to `arm32_retention.bn` (emit_func was at the 500-line cap). Adversarial review clean (6
      vectors); native arm32 baremetal (QEMU) conformance 316/0; unit tests pin the fused CMP-only emit
      and the int64 exclusion.
- **T4 — hoist loop-invariant slice descriptors / fields out of loops — 🔵 OPEN (reduced to a native
  regalloc lever). SHARED (fannkuch DOMINANT + richards), backend-neutral part refuted.** The
  plan's original framing (alias-precise load-forwarding / LICM in iropt) was investigated and is a
  **root-caused negative** — see done log ("T4: iropt LICM-of-extract is a register-pressure trade-off").
  Summary: at `-O1` the descriptor is already a clean loop-invariant SSA aggregate (nothing for
  alias/RLE to do); the per-iteration reload is the NATIVE backend re-lowering `OP_EXTRACT` of a
  memory-homed aggregate under register pressure. A pure-iropt LICM-of-`OP_EXTRACT` helps richards
  (~2%) but regresses fannkuch (~1.5%) by extending live ranges → more spilling, and the two cases
  are NOT separable pre-regalloc (equal redundancy; only pressure differs). The commit is preserved
  (not landed). Remaining real levers: (a) native regalloc keeping a loop-invariant extracted scalar
  in a callee-saved reg **only when it pays** — this IS the refuted "home-more-values / interval-
  splitting" neighborhood, so needs a pressure model + all-benchmark A/B; (b) the richards-only
  distinct-pointee-type field-alias piece (`field_forward_analysis.bn` `storeKillsPath`) — a genuine
iropt win, ✅ LANDED `2fa428d8b` (2026-09-21) — but a NO-OP on richards/fannkuch
  (byte-identical output; the plan's `s.current` example is same-param, already handled). It is a
  correct general alias-precision improvement, all-backend conformance green + adversarial-review
  clean, that fires only on the "distinct-typed managed-ptr params, store through one between loads
  of another's field" pattern the benchmarks lack. SOUNDNESS is TBAA-dependent — see the SPEC
  QUESTION entry above; revert if the spec author rules not-TBAA.
- **T5 — loop-aware BCE via monotonic-induction range facts — 🔴 fannkuch target RETIRED as UNSOUND
  (investigated 2026-09-21, work-3); see below.** The plan's premise — the flip-loop guard `i < j`
  with `j` starting at `k = perm[0]` "provably `< len`" — is FALSE: `k = perm[0]` is an arbitrary int
  loaded from the slice, with NO compiler-provable upper bound (fannkuch is safe only by the
  permutation invariant `perm ∈ [0,n)`, which dataflow can't see). Monotonic-induction facts prove
  `0 ≤ i < j ≤ k`, `j ≥ 1` — but CANNOT bound `i`/`j` above by `len`, so eliminating either
  `perm[i]`/`perm[j]` check would drop a load-bearing bounds check (silent OOB if `perm[0] ≥ n`).
  Both backends correctly KEEP these — there is no *sound* native↔LLVM gap here (the phase-3 doc
  deferred "descending loops" as "needs more proof"; for this loop it's an *impossible* proof).
  **Option for later (if the perf is wanted):** a sound *hoist* — check `k < len` ONCE before the
  flip loop (faulting there), then drop the per-iteration checks; removes 4 instrs/iter but moves
  the fault point earlier (a fault-location semantics call the user owns). The general
  descending-induction `i < j` BCE (for loops where `j`'s start genuinely IS `< len`) is sound and
  buildable but doesn't help fannkuch, and on managed slices is blocked behind the in-flight
  managed-slice length-coalescing. `iropt/bce_loop.bn`.
- **T6 — native peephole + regalloc polish — 🔴 OPEN, unclaimed (work-4's 2026-09-21 claim released 2026-10-12; (a) and (b) done).** "Drop branch-to-fallthrough" is 🟡 CLAIMED 2026-10-15 by the native-code-placement session as part of block layout (all three native backends; `plan-native-code-placement.md`); the rest stays OPEN.** dead-load elim, drop branch-to-fallthrough,
  phi-copy coalescing, small-const immediates, don't-home register-resident params, right-size leaf
  frames. `aarch64_emit.bn`, `native/common/regalloc_*.bn`, `common.bn`. NOTE: coalescing / home-fewer
  is the OPPOSITE of the refuted home-more — validate against the interval-splitting regression.
  - **Measurement infra landed `ddc1c091a`**: `perf/007_bucket_count` (loop + inner if-chain,
    phi/spill-heavy) and `perf/008_reg_pressure` (8 reductions + min/max, pressure canary). Both
    deterministic (native == LLVM), suite-friendly iteration counts; scale up locally (×~100 iters)
    for A/B timing.
  - **Finding (disasm + A/B at -O2, the gap-defining level).** The literal "adjacent
    store-then-reload local" dead-load is an -O0 artifact — `mem2reg` promotes those locals at -O2 and
    it vanishes; a store-then-reload peephole would not move the -O2 gap. At -O2: **008's gap is
    CLOSED** (native 0.08s == LLVM 0.08s; was 2.25× at -O0). **007's gap PERSISTS** (native ~1.23s vs
    LLVM ~0.70s, ~1.75×), dominated by (1) **phi-copy explosion** — 37 reg-to-reg movs/iter vs ~13
    work-instrs — and (2) **spilled-constant reloads**: the increment `1` is materialized + spilled to
    7 slots and reloaded per-iter (`ldr; add`) instead of `add …, #1`; loop-invariant thresholds are
    likewise spilled + reloaded.
  - **Direction chosen: small-const ALU immediate-folding** (extends the landed T3 `native/fold` pkg;
    fold small ints into add/sub/and/or immediates + don't spill/rematerialize constants). Safe,
    reduces pressure (no interval-splitting regression), kills the spilled-const dead-loads. Phi-copy
    coalescing is the bigger 007 lever but touches regalloc core (regression risk) — deferred behind
    the safe immediate-folding.
  - **aa64 ADD/SUB immediate fold LANDED `f1989126b`.** `fold.AddImmFoldableConsts` marks an
    OP_CONST_INT used only as an ADD/SUB operand (ADD either operand w/ a register sibling; SUB
    subtrahend only; result ≤ word; value in [0,4095] or, sign-swapped, [-4095,-1]); it rides the
    `add/sub #imm` immediate instead of being materialized + (under pressure) spilled/reloaded.
    Controlled same-tree A/B (-O2): 007_bucket_count ~1.28s → ~1.07s (~15% faster; the increment `1`
    was spilled to 7 slots + reloaded per iter — folding it also freed the reg file, cutting phi-copy
    movs: main 451→423); 008_reg_pressure unchanged (no regression). Adversarial review clean; native
    aa64 conformance 3047/0; hygiene 20/20.  Also split RegMap flag accessors → `regalloc_flags.bn`.
    **Remaining: (a) ✅ DONE `abb168186` — add/sub-imm fold ported to x64 (signed imm8/imm32,
    no operation swap) and arm32 (rotation-0 modified-immediate, sign-swap negatives, wordBytes=4
    excludes int64 pair-add).  Shared analysis reused; per-backend helpers in x64_fold.bn /
    arm32_fold.bn.  Native conformance x64 3048/0, arm32 3002/0; unit x64 316 / arm32 405; x64 disasm
    confirms `addq $0x1` fires.  (b) AND/OR/EOR logical-immediate folding — ✅ DONE `b2aa6d919` (see done
    log); (c) phi-copy coalescing (the bigger 007 lever — regalloc-core, regression risk) — 🔵 OPEN,
    unclaimed.**
  - **Plan (decided 2026-09-25):** (b1 ✅ `96b39fd89`/`54592d56d`/`d35da4a89`) fail-loud fixes for the encoders on the fold's path; (b2 ✅ `f0a7f78fe`) replace the
    per-kind compare/add folds with ONE `fold.ImmOperandConsts(f, fits)` analysis + one `FoldedImm` flag
    (per-backend predicate + shared encoding helpers; uniform width guards) and make `getOperand` fail loud on
    fold-flagged ids; (b3 ✅ `b2aa6d919`, with the arm32 file split `fa9647492`) the AND/OR/XOR immediate fold on all 3 backends (+ aa64 `tst a,#k`, XOR-all-ones →
    MVN/NOT, arm32 BIC); then folded values out of LinearScan/PlanFrame; then the assembler hardening sweep;
    then (c).  Each step lands separately.
  - **Survey findings (2026-09-25, T6(b) understand pass; aa64 -O2; counts from disassembly cross-checked
    against the -O2 IR):**
    - **Logical-immediate opportunity:** 295 AND/ORR/EOR/TST sites with a constant source across perf
      001-008 + the 8 macro benchmarks + 32 bit-twiddling conformance programs (222 encodable, 95 in loops);
      1178 in `bnc` itself (1067 encodable, 666 in loops).  Constants are never interned (IR-gen emits one
      per literal; 94% have a single use): of 1485 constants with a logical use, 1439 are used only by
      logical ops, so an exclusive-use rule suffices for (b).  The aa64 tst-fold's AND operand is a constant
      in 55 of 71 cases (53 bitmask-encodable) — the tst path must emit `tst a, #k` once those constants
      fold.  Biggest non-encodable group: XOR with all-ones (→ MVN / NOT).
    - **Folded values still take part in LinearScan** — 🔴 OPEN, unclaimed (work-4's claim released 2026-10-12;
      re-checked then: intervals are still built for every id, a folded one only skipped when homes are recorded)
      (`native/common/regalloc_scan.bn` ~321-355; intervals
      built for every id, fold flags only consulted after assignment): a folded constant can hold a pool
      register it never uses for its whole interval — shown on aa64: one shared add-folded constant (10 uses
      in a loop) left x6 idle while 4 accumulators spilled every iteration; the 10-separate-constants
      version used x6 and spilled 3.  Fix: drop fold-flagged ids from the intervals / spill costs before
      LinearScan and from PlanFrame.  Affects every existing fold; directly relevant to (c).
    - **Nil compares are not folded** (the compare fold only accepts OP_CONST_INT): 5762 unfolded
      compare-only zero constants in `bnc`'s disassembly (4632 in loops) — a larger opportunity in `bnc`
      than the logical fold.  Fix: treat OP_CONST_NIL as immediate 0; better, fuse compare-with-zero +
      branch into `cbz`/`cbnz`.
    - **Strength-reduced MUL/DIV/REM constants are still materialized and homed** (aa64
      `aarch64_muldiv.bn` consumes them via `constDivisor` but never marks them folded): 648 in `bnc` (566
      mul, 82 div/urem); some are stored to slots never read.
    - **Cross-kind constants** (✅ folded since `f0a7f78fe`): folding a constant whose uses span kinds (compare + add) would catch 289
      more in `bnc` (all the value 1 in managed-slice destructor loops).
    - **(-O0) a constant LHS operand is materialized and then overwritten** (x64, e.g. `0x0F & x`: a
      dead `mov r13, 0xf` immediately overwritten by the reload of x; gone at -O2) — an IR/regalloc
      artifact, not the fold; found by the b3 x64 review.
    - **iropt does no integer constant folding** of all-constant binary ops / compares, nor identities
      (x&0, x&-1, x|-1, 0-x), nor NEG/BITNOT of a constant — so `x & -16` / `x & ~15` reach the AND as a
      unop-of-constant and miss any immediate fold; 79-102 both-constant logical ops survive to codegen.

Order: T1 → T2 → T3 → T4 → T5 → T6.

### record-churn residual is SROA-pinned aggregate copies, NOT the SIMD ceiling — findings 2026-09-24 — 🟡 IN PROGRESS (claimed 2026-09-29, claude/exciting-davinci-wahyt2 session; SROA copy-out split + dead-phi elimination ✅ LANDED `9da1662f`/`9c934585`, see done log)

Profiled on x64 (callgrind instruction counts; no PMU in the VM) + static aa64 disassembly of a
cross-built object, bnc from main `abb168186`, `--emit-llvm` for the shared IR. x64 record-churn is
12.1× native/llvm user CPU (see the x64 suite baseline above). Per inner-loop element: **x64 native
217 instrs (137 mem ops, 105 of them stack), aa64 native ~150 (static), LLVM 25 (0 stack ops)**;
whole program N=4000: native 3.86G vs LLVM 0.92G instructions. LLVM's SLP (fields 4–7 in `xmm`)
accounts for only ~4 of its 25 instrs.

**CORRECTION** to the round-3 conclusion (claude-todo-done "residual is now essentially the
integer-SIMD ceiling") and `plan-native-vectorization.md`'s "record-churn residual is `add.4s` SLP":
the dominant residual is scalar — after `mix` is inlined, TWO `Record` allocas stay in memory in the
loop (the inlined callee's `m` and the caller's `var m`), on BOTH native backends: each iteration
zero-inits both (8 field stores each), stores fields, whole-reloads, does three 32-byte copies
(callee m → caller m → `out[i]`), and reloads 8 fields back into the carry. On x64 the 4-byte field
stores feeding 16-byte `movups` reloads are also a likely store-forwarding stall (fits time ratio
12× > instruction ratio 8.5×). The latch's ~60-instr phi-copy shuffle on x64 is register pressure
that mostly follows from the same live aggregate state.

**Re-profiled 2026-09-29 (bnc main `f4570cfdf`): the aggregate-copy premise above is RESOLVED** — the
optimized IR's inner loop has no `Record` alloca and no aggregate copy (8 field loads, 8 ops, 8 field
stores). x64 native/llvm user CPU is ~4.5× (0.19s vs 0.04s at N=4000). What remains, by backend:
- **x64 (126 instrs/element): register allocation.** x64 homes only RBX/R12–R15 (5 regs,
  `x64AllocatablePool`); R10/R11/RCX/RDX/R8/R9/RDI are a fixed scratch pool and `CallerSaved` is
  deliberately empty. The loop has ~18 live scalars (8 carried fields, 8 loaded fields, index, bound),
  so most round-trip `[rsp+..]` every iteration. aa64 closed the same gap with caller-saved arg-bank
  homes (Stage 5d); x64 has no equivalent.
- **aa64 (67 instrs/element, static): nearly register-resident.**
- **Both:** (a) the `arr`/`out` managed-slice header allocas' ADDRESS is materialized (`sp+off`),
  spilled and reloaded, then data/len are reloaded — loop-invariant (the "managed-slice header
  reloaded" item below); (b) the elided aggregate load's element address is stored to its slot
  and reloaded within the iteration.  (Latch phi-copy moves are gone since 8ef99bd39; field loads
  sit at their uses since ac6d08b92; dead eviction stores are gone since 6de81730a.)

- **n-body is ~90% software `math.Sqrt` on BOTH backends — 🔵 OPEN (found 2026-09-24).** callgrind:
  native 88%, LLVM 90% of instructions in `math.Sqrt`'s bit-by-bit loop (neither emits `sqrtsd` /
  `fsqrt`); the source notes "a hardware sqrt intrinsic may replace this as a fast path later". So
  n-body's native/LLVM ratio is essentially the codegen gap on that one integer loop, and both
  backends are far from C (which uses `sqrtsd`). A hardware sqrt (per-arch asm or an intrinsic the
  backends lower) is the large lever for n-body; the loop's native codegen (spilled loop-carried
  values, shift counts reloaded into `cl` from stack slots) is the gap lever.
- **aarch64 `emitCallIndirect` diverges from `emitCall` (latent)** — 🔵 OPEN (found 2026-10-07, work-3, by the
  review of the x64 counterpart's fix).  `pkg/binate/native/aarch64/aarch64_call_indirect.bn` `emitCallIndirect`
  keeps its own argument loop: a float past D7 is dropped (`if nsrn < 8`, no stack store — the slot is reserved
  but never written), an HFA goes down the GP path (`emitCall` handles HFAs), stack arguments are always stored
  8 bytes wide, and it keeps sret / aggregate / multi-return collect paths that cannot work (PlanFrame gives
  OP_CALL_INDIRECT no data region; they now fail loud through `NeedAlloc`).  Unreachable from real programs:
  OP_CALL_INDIRECT lowers only the `_call_shim_*` intrinsics, whose arguments are words and whose result is a
  scalar or nothing.  Fix as on x64: share `emitCall`'s argument placement and fail loud on an aggregate result
  (arm32 already does — it shares `emitCallArg` with `emitCall`).

- **Native: an elided aggregate load's address lives on the stack, not in a register** — 🟡 IN
  PROGRESS (claimed 2026-10-01). When `AggLoadElidable` lets a load alias its source, the load's
  value is just the source address, but aggregates are never register-allocatable, so the address
  is written to the load's spill slot and reloaded at every extract (record-churn: `arr[i]`'s
  address stored and reloaded each iteration). Make an elided load's address an allocatable
  pointer value on all three native backends.
  - **Re-measured 2026-10-04 on the x64 RCX/RDX homes + the non-SIB GEP fix — still a net loss; parked.**
    record-churn N=300 x64: 7,263,549 → 8,253,016 instructions (+13.6%) with the address allocatable
    (mix loop 56 → 67 instructions). The address takes R14 and three carry lanes spill (stack slot
    store+reload each, plus latch copies). Root cause unchanged: the spill cost (9 uses × loop weight)
    overstates what spilling the address costs (1 store + ~2 reloads, since the retention cache reuses
    a reload across consecutive extracts). Copy-partner eviction pricing alone: neutral (+0.1%).
    Revisit with a spill-cost model that accounts for retention reuse, or after RAX / RDX-in-hot-code
    homes add registers.
  - **Investigated 2026-10-01 — not a net improvement as-is.** Implemented
    (all three backends; set `AggAddrRegLoads` = elided loads whose every use is an extract's
    aggregate or a store's value, threaded into liveness and handleResult). record-churn N=50 x64
    instructions (callgrind): 797,726 → 830,672 (+4%). Root cause: register pressure. The x64 home
    pool is 9 registers; the mix loop has 8 carry lanes + `i` + the address + the out GEP. The
    address takes a register, and the scan then cascades: an untied latch value (cost 300) evicts
    a lane phi (cost 210), whose own latch value then evicts the next — 4 lanes spilled instead of 1.
    Pricing eviction by value + direct copy-tie partners stops the cascade (805,878, +1%), but the
    address still displaces a lane, and its spill-cost (9 uses × weight) overstates the real cost
    of leaving it spilled (the scratch reload cache made it ~1 store + 3 reloads). The pricing
    change alone (address off): 798,634 (≈ neutral). Code parked locally (not landed).
  - The hot loop is the mix loop (N² iterations; the checksum and seeding loops run N times), and
    its pressure is the 8 carry lanes + `i` + the address + the out GEP against a 9-register home
    pool. The structural fix is a larger home pool (RAX/RCX/RDX/R10/R11 are scratch-only; LLVM
    allocates all 15). (The x64 `imul`-immediate fold frees the checksum loop's 8 multiplier
    registers, but that loop is cold.)
- **native code placement (x64, aarch64, arm32): deliberate loop/function placement policies** — plan: `plan-native-code-placement.md` (tooling T2-T5, then block layout, then policies; open decisions listed there) —
  🟡 IN PROGRESS (claimed 2026-10-10). Identical machine code runs at very different speeds depending
  on where it lands: `blockLiveBefore` (byte-identical, same instruction count) is 12.5% slower in one
  native bnc build than another; fannkuch-redux is 12.7% faster with identical instruction counts,
  and the one visible difference is that its inner loop (0x5f bytes, 16-byte-aligned header) spans
  3 instead of 4 32-byte fetch windows (hypothesis, not yet tested). Today functions and loop headers are 16-byte aligned (`X64_FUNC_ALIGN`/`X64_LOOP_ALIGN`,
  LLVM's generic x86-64 values). Per-pair self-compile timing varies ±1–3 s (2–6%) with code
  placement (per-function padding) and stack placement (environment size), which makes A/B results
  of ~1% unreadable. First test: does aligning small hot loop headers to 32/64 bytes (when the pad is
  small) make the base fannkuch build match the faster one? This VM exposes no hardware counters
  (no cycles / front-end stall events), only cpu-clock sampling (`perf` from
  linux-tools-6.8.0-31). Blocks the decision on turning `-fx64-rax-home` on by default (see the done
  entry for `edeabc7d1`): on this Xeon it ran −0.21% instructions but ~+1.3% user time on the native
  self-compile, and mixed benchmark results.
  Progress: tooling commit 1 (hidden `-fnative-place-seed` / `-fnative-place-mode`, all three native
  backends) landed as binate `417f660bd` (2026-10-16); tooling commit 2 (static report
  `perf/placement/layout.py`) landed as binate `f05342e5d` (2026-10-18); tooling commit 3 (timing driver
  `ab.py`, analysis `stats.py`) landed as binate `4f9e3c75b` (2026-10-18); done entries for all three.
  Phase-0 calibration ran 2026-10-19/20 on the x86 VM (results in the plan); its follow-ups landed as
  binate `15f9d7ac4` (usage text test), `ffe4a8e3d` (Ctrl-C tests) and `5ff452880` (ab.py page-cache drop,
  seed-by-seed builds); the Holm correction of the selection guard (user decision 2026-10-20) landed as
  binate `3f95bef54` (2026-10-28). Block layout (design in the plan; its questions decided 2026-10-30): commit 1 (condition-inversion
  helpers) landed as binate `8a359925c` (2026-10-31), commit 2 (plan plumbing in `native/blockplan`,
  `-fnative-block-layout`) as `779bdd51e` (2026-11-01), commit 3 (x64 elision and inversion) as `8b6b38ab0`
  (2026-11-05), its follow-up making a branch whose two arms are one block a jump whenever the plan falls
  through (user decision 2026-11-05) as `85113ffce`; next commit 4 (aarch64) and the rest of the series,
  then the placement policies; a JCC-erratum mitigation experiment is motivated by the blockLiveBefore
  result. User
  decisions on commit 3 (2026-10-18): keep the selection order (the Decisions rule, geomean first), keep
  the 1% text budget summed over workloads, and make ab.py refuse a reference run under 0.5 s of CPU
  unless --allow-short-runs (binate `0a6a3aeaf`). Tooling commit 4 (the placement probe,
  `-fnative-place-probe=SYM -fnative-place-probe-phase=P`, plus layout.py / ab.py support) landed as
  binate `053d743c1` (2026-10-19). Pending user confirmation: the placement switches are now also an error
  with `--emit-llvm`. Pending user decision: on Mach-O, `--expect-seed` in shift mode fails only when inexact rows
  outnumber exact ones (dead-strip moves functions); the exact alternative is an option that reads the
  kept object files.
  Open (found 2026-10-18 by `layout.py --expect-seed`): phase mode does NOT survive a dead-stripped Mach-O link
  by ld64.lld. ld64.lld aligns each atom only to the largest power of two dividing its offset, so once a
  stripped atom (or the unnamed leading-filler atom) is dropped, whole objects move off their phase (97 of 244
  functions in fannkuch-redux; the same objects linked without -dead_strip all pass). `place.bni` and
  `perf/placement/placehash.py` claim the opposite and must be corrected. Unverified: Apple ld64 / ld-prime,
  which bnc uses on macOS; run `layout.py BIN --expect-seed S` on a Mac build to check. If it also loses the
  phase, the compiler needs a fix (e.g. a symbol on each leading filler, or no subsections in seeded builds).
- **native backends keep every copy of a weak function: no per-function section / COMDAT group** — 🔵 OPEN.
  The LLVM path emits each generic instantiation and other shared definitions as `weak_odr` in its own COMDAT,
  so the linker keeps one body. The native backends (x64, aarch64, arm32) put weak functions in the object's
  single `.text`; the link binds the symbol to one copy but every other copy's bytes stay. In the x64 native
  `cmd/bnc` (built -O2 by bnc at binate `417f660bd`) 494,535 of 13,591,036 text bytes (3.6%) are code outside
  any function, and 51 weak functions (e.g. `stdx/slices.Append` and `containers/table.Table.Remove`
  instantiations) have block labels in bodies other than the kept one (`perf/placement/layout.py` reports the
  outside-function bytes). A native-vs-LLVM gap in code size and i-cache footprint, and it shifts placement.
  Fix: emit each weak (and linkonce-style) function in its own section in a COMDAT group (ELF `SHF_GROUP` /
  `.text.<sym>`; Mach-O relies on atoms plus coalescing, check what the linkers do), on all three backends and
  in bnld; add a link test that two objects defining the same instantiation produce one body.
- **LOW: `bnc --keep-objs` keeps no package objects when building a program** — 🔵 OPEN. `cmd/bnc/main.bn`
  removes the compiled `.o` files after the clang link unconditionally (and the bnld path keeps only the start
  stub), so `--keep-objs` ("keep intermediate .o files") is honored only by library and `--test` builds. Seen
  2026-10-18 while trying to inspect native objects. Fix: guard every removal on `cli.KeepObjs`; add a cmd/bnc
  test.
- **bnld writes no symbols for defined functions (Mach-O or ELF)** — 🔵 OPEN. A program linked with
  `--linker bnld` has a symbol table holding only its undefined imports (Mach-O `buildMachoSymtab` in
  `pkg/binate/link/dynmacho.bn` writes one UND nlist per import; the ELF output has no `.text` symbols at all),
  so profilers (`perf`, `sample`), lldb backtraces and `perf/placement/layout.py` cannot name any function in
  it. Seen 2026-10-18: fannkuch-redux linked by bnld for x86_64-linux and aarch64-darwin. Fix: emit a local
  (or global, per the input binding) symbol for every defined function and data object, as clang/ld do, with
  sizes on ELF; add link tests that read the symbols back.
- **LOW: `bnc --build-dir <dir>` with a nonexistent `<dir>` reports only "native backend failed to emit
  object (arch=...)"** — 🔵 OPEN. Each object write fails because the directory is missing, but the
  message names neither the path nor the cause (seen 2026-10-15 while validating the placement tooling;
  the conformance/perf scripts create the directory first, so they never hit it). Either create the
  directory or report the failed path and errno; add a cmd/bnc test.
- **LOW: assembler has no arm32 UDF encoder or parser; aarch64 UDF is reachable only through
  `asm/aarch64/isa.ExceptionGen` and the text parser** — 🔵 OPEN. Comprehensive-assembler rule: add an
  arm32 `Udf` encoder + parser and a public aarch64 `Udf`. Found while designing placement filler
  (which uses BRK/BKPT instead).
- **native allocator: a tie hint is lost when the first-allocated partner takes a register the
  other cannot use** — 🔵 OPEN. `LinearScan` (`native/common/regalloc_linear_scan.bn`) honours a tie
  (`pickPartner`) only if the partner's register is eligible for the later interval; nothing steers
  the FIRST-allocated interval toward a register its partners can also take. Seen in record-churn's
  mix loop while freeing RDX (fixed there by `981151c9b`, which stopped native no-ops declaring
  RCX/RDX): lane phi `v842` (live only in the loop header) took RCX, but its update `v391 = add v689
  v842` was live across an instruction declaring RCX/RDX (an `sp_restore`), so it could not share
  RCX — the hint failed and the loop gained a two-address copy and a back-edge copy (+2 instructions
  per iteration, record-churn +2.5%). Any per-register clobber (`RegClobbers`, also callee/caller
  spans) can split a tie this way. Possible fixes: when picking a free register for an interval with
  tie partners, prefer one eligible for the partners' intervals too (they are known up front); or
  allocate tie groups together. Reproduce: `rc/main.bn`-style loop with a value carried across a
  statement end and a declared clobber inside the loop body.
- **x64 `rt.MemZero`** (zeroing each `make_slice`) is a 4×-unrolled 8-byte store loop reloading its
  zero constants from 4 stack slots — 11.6% of native instructions; LLVM uses glibc `rep stosb`.
  Covered by the x64 MemZero/MemCopy item under native vectorization (A) (being worked on
  separately) — not duplicated here.

### native vectorization (SIMD) — V1 asm encoders FIRST (see plan-native-vectorization.md) — 🔵 OPEN

Resurrected + re-scoped 2026-09-21 (FP-register homes just landed → a float register class exists;
the visible vector frontier is record-churn ~4.75× integer `add.4s` SLP + the FP kernels + the
always-wanted memory primitives). Endpoint is full native↔LLVM parity, so these are planned, not
profile-gated. Much is INTEGER SIMD (record-churn, memory primitives) → not gated on the deferred
FP-arithmetic work. Full plan + sequencing: `plan-native-vectorization.md`.

- **V1 — SIMD asm encoders + vector-register model — 🟢 aa64 + x64 COMPLETE; arm32 NEON deferred.** The
  foundation for the two priority arches is landed (unblocks the (A)/(B) tracks below); fully
  unit-tested (assemble → assert bytes vs clang). Per arch, independently landable:
  - **aa64 NEON** (`asm/aarch64/aarch64_neon*.bn`): ✅ COMPLETE (core `03141db1e..be6f4ecd4` +
    follow-ups `a722230e4..e325a88b1`; see done log).  Comprehensive per the user directive: V-register
    model + arrangements, packed int/bitwise, vector load/store (+post, +LDUR/STUR for signed offsets),
    lane ops, packed FP, the FULL MOVI/MVNI/FMOV modified-immediate matrix, and multi-register LD1/ST1
    (1–4 regs).  The latent Add/Sub negative-immediate footgun was fixed as part of this.  Golden tests
    vs clang throughout.
  - **x64 SSE2** (`asm/x64/x64_sse*.bn`): ✅ COMPLETE (landed `7a01b88ae..0fe9ac7ac`; see done log) —
    packed int/bitwise (Padd*/Psub*/Pmullw/Pmulld/Pand/Por/Pxor/Pandn), packed FP (Add/Sub/Mul/Div/Min/
    Max/Sqrt ps/pd, Cmpps/pd + CMPP_*, FP-bitwise), packed moves (Movdqu/Movdqa/Movaps + load/store),
    Rep_stosb/q, and shuffles/interleave (Pshufd, Shufps/pd, Movddup, Punpck*, Unpck*, Pshufb).  Golden
    tests vs clang; adversarial-reviewed (no bugs).
  - **arm32 NEON — 🔵 DEFERRED (2026-09-22, user: "defer it, for now").** `asm/arm32` has scalar VFP
    but no Advanced-SIMD (NEON) layer.  Building it is a substantial A32 NEON encoder layer (its own
    D/Q-register encoding scheme, distinct from aa64); NEON is optional/absent on many arm32 targets
    (baremetal), where the existing scalar path is the universal fallback.  Pick up when arm32 SIMD
    is actually wanted — not a blocker for the (A)/(B) tracks, which start on aa64/x64.
- **(A) SIMD memory primitives — IN PROGRESS (claimed work-2).** Off V1, FIXED vector regs (no vector
  regalloc); hand-`.s`, `#[build]`-gated. Metric: native ABSOLUTE time hits the `bzero`/inline-NEON bar.
  - **aa64 `rt.MemZero` → DC ZVA — ✅ LANDED `d962b76e4`** (~2.5× on 1 MiB fills; perf/009_memzero).
  - aa64 `rt.MemCopy` → wide `ldp/stp q` — 🟡 IN PROGRESS. Parser bridge ✅ LANDED `2329b187c` (text
    assembler now parses vector-`q` ldr/str/ldp/stp → V1 Vldr_q/Vstr_q/Vldp_q/Vstp_q). REMAINING:
    (i) split `MemCopy` out of rt_managed.bn into a `#[build(!is(arch,"aarch64"))]`-gated rt_memcopy.bn
    (mirror rt_memzero.bn); (ii) write memcopy_aarch64.s (wide ldp/stp q + tail); (iii) measure
    (perf/010_memcopy) + adversarial review + land.
  - Follow-ups from the bridge review (not blockers): (a) the text assembler + V1 ldr/str/ldp/stp
    encoders SILENTLY mis-encode out-of-range/misaligned offsets (imm9 `&0x1ff`, imm7 `/16 &0x7f`,
    scaled `/16`) — pre-existing, affects the GP path too; harden with encoder-level `a.SetError`
    (like the GP unscaled path). (b) add parser tests: GP ldp/stp fall-through, and rejection of
    pre-index/reg-offset/label/mismatched-reg vector-q forms (behavior verified correct, untested).
  - aa64 `rt.MemZero` hardening — 🟡 IN PROGRESS (claimed 2026-09-25, work-2): memzero_aarch64.s
    returns silently on size < 0 instead of aborting (rt.bni contract) → tail-branch to rt.Panic like
    memcopy_aarch64.s; the MemZero test caps at size 95, never reaching the DC ZVA path (>= 256) →
    add a wide-size test.
  - x64 `rt.MemZero`/`rt.MemCopy` → `rep stosb`/wide-SSE / `MOVDQU` — 🔵 OPEN (needs the x64 text
    assembler taught `rep stos` + `movdqu`).
  - (`MemCompare` profile-gated.)
- **(B) arithmetic SIMD — the parity work (large), roadmap:** B1 vector register allocation (width-
  generalize the landed FP-register class) → B2 SLP vectorization (pack struct-field/adjacent scalar ops
  — record-churn's `add.4s`) → B3 loop auto-vectorization (FP kernels; sequence last).
- **Idiom recognition** (between A and B): recognise memset/memcpy loops in compiled code → lower to (A).

Order: V1 (aa64 first) → (A) → idiom recognition → B1 → B2 → B3. Each independently landable/measurable.

### IR optimization passes (help LLVM + native backends + the VM) — 🟡 OPEN

- **Pass infra + mem2reg + BCE** — design settled
  (`plan-ir-opt-passes-bce.md`, `plan-mem2reg-phase2a.md`): bnc `-On` gate
  (distinct from --cflag, implying it for LLVM); phases (1) infra+gating,
  (2) mem2reg-lite, (3) bounds-check elimination. Constant-index BCE landed;
  mem2reg is Phase 2a. BCE is also the top lever for bni LOAD time
  (rt.BoundsCheck ≈ a third of load self-time) and helps VM-executed code.
- **Multi-way-branch IR construct:** `genSwitch` lowers to a linear if-else
  chain; LLVM -O2 jump-tables it, but the native backends and the bytecode
  path (no BC_SWITCH) stay linear. Add a dense-integer multi-way branch
  lowered per backend (LLVM `switch` / native jump table / `BC_SWITCH`).
  Baselines landed: perf/003_dispatch_switch vs 004_dispatch_ifchain. (A
  jump-table rewrite of the VM's own execLoop dispatch is LOW value since the
  dispatch reorder — cheap inline comparisons remain.)
- **Opt-level conformance-matrix dimension (CI; agreed 2026-08-27):** the
  passes only run at -O1+, conformance runs -O0 → no end-to-end coverage.
  Make optimization level a matrix dimension. **BLOCKER for the LLVM lane:**
  `clang -O2` reddens ~200 conformance tests (managed/refcount/dtor/iface/
  fmt) — NOT the IR passes (the same tests pass on native -O2); likely latent
  UB/strict-aliasing that clang exploits — its own investigation, a real
  correctness concern. Reproduce: `BINATE_FLAGS=-O2 ./conformance/run.sh
  builder-comp`. The native -O2 lane is clean modulo the mem2reg grounding
  fix.

### VM execution speed (bni) — 🔵 OPEN (unblocks the double-VM lane)

A faster VM lets the full double-VM lane return and speeds every VM lane.
Landed so far (done log): dispatch reorder `835ec63bc` (~1.7× on fib),
execArithOp float-bail fix `63676b720`. Open:

- **Re-land the same-function frame-skip (un-revert `9c7ef5518`, ~12% fib).**
  It was reverted (`0d5f786a8`) for an int-int regression whose real cause —
  the VM leaking `vm.SP` on raw aggregate call results — is FIXED
  (`20c51d0ca`); the optimization itself is correct. Gate the un-revert on
  builder-comp-int AND builder-comp-int-int + pkg/binate/vm unit tests.
  Still open after re-landing: the 5 colder frameLocals sites (needs a
  vm_exec.bn split — it is at the file-length cap), pushFrame's frame-header
  write + register zeroing, and the @Vec receiver RefInc on vm.Funcs.Get.
- **VM-internal bounds checks** (`regs[]`, `code[pc]` — several % of fib and
  growing): tactical `unsafe_index` on the proven-safe hot paths (register
  indices validated at load; pc bounded) as a stopgap, vs waiting for the
  compiler BCE pass above (the real fix — but note the `code[pc]` check is
  NOT IR-BCE-eliminable; it stays a tactical case either way).

### bni load time — 🟡 OPEN (levers need a design discussion)

Loading toolchain-sized graphs (parse → typecheck → IR-gen → lower) is
memory-management-bound (profile in the done log: ~two-thirds
alloc/zero/free — `rt.MemZero` via the generic `rt.Alloc` scales with total
allocation VOLUME — plus rt.BoundsCheck ≈ a third of self-time). Measure at
-O2. After the O(n²) sweeps (done log), the levers are:

- **Bounds-check elision** — the IR BCE pass above.
- **Cut allocation COUNT** — design-level; do not pick unilaterally (partly
  owned by others).
- **lookupFunc*/lookupFuncSig per-lookup allocation (small):** call sites are
  consolidated (`3d078c4c2`, done log) but each remaining lookup still does a
  CopyStr + qualify-concat per call — intern the qualified key or hash the
  (pkgPath, name) components without materializing it.

### Double-VM (`*-int-int`) lane — 🟡 stopgap in place

GREEN via the representative-subset stopgap (`083e1f334`; the full saga —
skip rounds, test-level sharding, the two O(N²) registration fixes — is in
the done log): types and ir run whole, each on one shard placed by cost
(binate `907e25509`), as do all cheap packages; every
compile/run-heavy `.split.vm` package (codegen, vm, native/*, asm/*, lint,
bnlint, bnfmt, parser, irdata) is skipped in THIS lane only (their logic is
covered by the single-VM and native lanes). Open:

- **Re-add the heavy packages once VM execution is faster** (section above) —
  or make the explicit per-package call that double-VM adds no coverage over
  single-VM for it (strong for the compiler-side packages, which `-int`
  already runs through one VM; weakest for `pkg/binate/vm` itself — prefer
  per-test skips there over losing its lane entirely).
- Residual mitigations still in tree for when packages rejoin: codegen's
  `TestEmitDebug` per-test skip (the DWARF path is unprofiled — profile
  before guessing; a 2026-05-13 cache attempt was a net LOSS, done log) and
  `pkg/asm/aarch64` (unprofiled, same hypothesis).
- Tune the int-int shard count / cap down once stable (60 min since binate
  `907e25509`); `build_interp_arm32` is still -O0 (possible -O2 follow-up).

## Standard library — pkg/std namespace migration

## Documentation hygiene

### Language spec doesn't state the package-path syntax the toolchain enforces — 🟢 minor, needs a decision (found 2026-09-27, work-3)

§16.2/§16.3 define a package path only as a `string_literal` (the package clause / import path), but
the loader rejects any path that is not a `/`-separated sequence of non-empty `[A-Za-z0-9_]` segments
("invalid package path …", `pkg/binate/loader/loader_load.bn` via `mangle.IsValidPackagePath`) — so
`package "ev.il"` is a user-visible compile error the language spec never mentions (the ABI spec,
§5.2, now documents it).  Decide whether the language spec should state the rule (a new constraint
rule-ID in §16.2, e.g. `pkg.clause.path`, with an `.error` conformance test) — it is a language-level
restriction, so it's the user's call, not a doc tidy-up.

### ABI spec — first version AUTHORED (docs 2fc2b2e); follow-up decisions open — 🟡 (2026-09-04)

The ABI spec now exists: `docs/abi/` (sibling to `docs/spec/`), 7 chapters +
index — scope/model (three convention layers; cross-producer
interchangeability), calling convention (per-target registers, sret,
multi-return, sub-word canonical form), dispatch convention (shim seam,
handle contract, trampolines, 7-slot cap), C boundary (type mapping,
c_export/__c_entry mechanics, arm32-linux HFA deviation), symbol naming (the
bn_ grammar), linkage/object format (bindings, sections, relocs, startup),
runtime-at-ABI-level (Draft; manifest stays gated on spec §20.2). Grounded in
a 7-reader implementation recon (2026-09-04). Marked Provisional — "ABI not
declared stable". Remaining owner decisions:

1. **Rule-ID wiring**: `abi.*` IDs use the standard lede grammar but are not
   in `rule-ids.txt` (extractor scans docs/spec/*.md only) nor the §4.5
   prefix table. Extend the apparatus, or leave the ABI spec un-extracted?
2. **Move vs cite** for the C-type mapping squatting in
   `pkg.cexport.signature` (16b): the ABI spec §4.2 states it with 16b as
   coordinate authority; slimming 16b to a citation is a language-spec edit
   needing ratification.
3. **Ratify spec-over-LLVM authority** for the empirically-pinned legs
   (multi-return register budgets incl. x64 x87 ST0/ST1; arm32
   sret-pointer-returned-in-R0): abi/01 §1.2 Note claims the spec is now the
   authority; confirm.
4. Whether/when any part gets declared **Stable** (abi §1.4).
5. `ir-backend-guidelines.md` rehoming (separate entry below): the ABI spec
   now covers its calling-convention/mangling/linkage material; the IR-vs-
   backend responsibility-split guidance still needs a home.

**Adversarial review DONE (2026-09-04):** 7 reviewers, 349 claims verified,
49 findings; all spec-text fixes applied (docs 6c27343 — incl. correcting
the stale main-native/deps-LLVM build claim, the retbuf sizing contract,
the multi-return-not-C-replicable mapping, buffer alignment rules, and the
coalescing-vs-TU-local symbol split), 16b status staleness fixed (ad91a26).
Implementation gaps found by the review are raised under MAJOR as the
"ABI review #1–#7" entries; the review's owner-decision items are the
"ABI review #8–#12" entries below.

### Code comments reference only normative docs + TODOs; rehome the implementation "specs" — 🟡 OPEN

Policy (in effect): code comments must not reference plan/design/notes docs.
The only doc references allowed in comments are **normative docs** (the
specification under `docs/spec/`) and clearly-labeled TODOs. Plan/design-doc
pointers (`plan-*.md`, `design-*.md`, `notes-*.md`) are being stripped repo-wide
so each comment stands on its own (Comments Stand Alone). Deferred follow-ups:

1. **`ir-backend-guidelines.md` needs a real home.** It is an implementation
   "spec" (the authoritative IR / backend / layout boundary), currently just a
   loose `explorations/` doc. Code-comment references to it are **kept for now**
   (treated as normative). Give it a proper home — a spec annex or a docs/
   implementation-spec section — so those references point at a real spec.
2. **`pkg-layout-spec.md` needs splitting + cleanup.** It mixes external
   (normative) and internal (implementation) specification; split the two and
   clean up. Code-comment references to it are **kept for now**.
3. **`claude-notes.md` code references (~41) — replace with spec references
   where they belong in the spec.** During the comment-sweep, pure-pointer
   `claude-notes.md` references whose comments stand alone are stripped; where a
   comment genuinely needs the normative content, the pointer should be replaced
   with the corresponding spec reference rather than deleted. Any such
   references left un-stripped by the sweep are tracked here.

## Test-flake watch

Intermittent, load-/environment-dependent test failures tracked for recurrence —
NOT known defects and NOT critical.  Before treating a red one as a real
regression, **re-run the named test in isolation.**  Each entry notes the date(s)
observed.

### `spec/11-interfaces/052_alias_same_identity` — suspected environmental one-off (observed 2026-07-10)

One failure during a saturated multi-mode `builder-comp` sweep; passed 3/3 in
isolation and clean in the concurrent `builder-comp-comp` run. The test is
deterministic (exact `"ok"`), `builder-comp` has no per-test timeout, and tests
run sequentially within a mode — so the lone red was almost certainly a transient
OS-level hiccup under load, not a real defect. A recurrence will reveal it.

### arm32 iface shape-test intermittent LP64-doubling flake (observed 2026-07-06) — suspected REAL bug, needs investigation

`TestEmitImplVtables{NonExtending,ExtendedConcat}Shape` (`arm32_iface_test.bn`)
~1/50 in the full ordered native unit run (never in `--run` isolation) fail relro
byte-counts with EXACTLY LP64-doubled values (24→48, 72→144) — ILP32 `IntSize=4`
not in effect at emit. Root cause UNKNOWN (target-global leak or a real gen1
emission-nondeterminism bug); guard `3ca73110` pins it, and do NOT widen the tolerance.

## Method values & function values (codegen)

### cross-mode coerced-agg func-value ABI — residual native-shim follow-ups
The cross-mode coerced-aggregate-ARG residuals — the iface/func-value by-address
fix, the >7-arg extern guard, and the sub-word/bool RETURN — LANDED via the by-address
ABI rework (`233cc82d`) + the >7-arg guard (`17cfc16b`); see claude-todo-done.md. An
observable native-struct-return-into-by-value-extern fixture (`dd3d8b59`) landed too.
Smaller follow-ups remain:

1. **shim-extends RETURN (cleanup, optional).** The sub-word RETURN was fixed VM-side
   (the 25117a2e VM-narrow mechanism extended to iface/func-value), since the sub-word/bool
   RETURN concern is VM-only. The review's cleaner shim-extends design (every backend's shim
   sext/zext's sub-word returns; drop the VM narrow) is deferred — a multi-backend,
   target-word-dependent change with a tail-branch→call-shape wrinkle.  Plan +
   per-backend shim sites + verification: [plan-funcvalue-shim-extend.md](plan-funcvalue-shim-extend.md).

(The x64 closure-shim soft-length split and the conditional func-value spill staging are
✅ DONE & LANDED — see claude-todo-done.md.)

See explorations/done/plan-funcvalue-byaddr-abi.md.

### Method values of interface values: `f := i.Get` with `i *I` is "cannot access field on this type" — 🟡 IN PROGRESS (claimed 2026-12-07, work-6, self-drive batch); was 🔴 OPEN (a missing feature; decided 2026-12-07; found 2026-12-03, work-6, review of the generic interface alias change; pre-existing, the same with a bnc built without it)

- Symptom: `var i *I = &s; f := i.Get` is rejected with "cannot access field on this type", compiled and on
  the VM, while the call `i.Get()` works.
- Spec: func.method-value (§10.11) makes `x.M` a method value for "x a value whose base type has method M"; it
  does not say whether an interface value's methods count.  Related: "A method missing on an interface value is
  reported as "cannot access field on this type"".
- Decision (user, 2026-12-07): "I think method values of interface values should work? is there a reason for it
  not to?" -- none found: nothing in the spec, the design notes or the function-value plans rules them out, and
  func.method-value.receiver already ties `x.M` to the call `x.M()`, which is legal through an interface value
  for any method but an object-unsafe one (iface.self.object-safety, which a method value inherits).
- Fix: the checker types `i.M` (i `*I`, `@I` or a `readonly` handle of either) as `*func(args) results`, the
  method's signature, and rejects an object-unsafe M as the call does; IR-gen builds a closure capturing the
  interface value (a `@I` reference-counted, as a `@T` receiver is) whose body dispatches through the vtable, so
  every backend reuses its closure and interface-call lowering.  Spec: say in func.method-value that an
  interface value's methods count.  Tests: conformance on every backend (raw and managed, a parent's method
  through a child interface, an `@I` outliving its source), a checker test for the object-unsafe case.

### Method values of a type parameter: `f := x.Get` with `x T`, T constrained by an interface declaring Get, is "cannot access field on this type" — 🟡 IN PROGRESS (claimed 2026-12-07, work-6, self-drive batch); was 🔴 OPEN (a missing feature; found 2026-12-07, work-6, while adding method values of interface values; pre-existing)

- Symptom: in `func call[T Getter](x T) int { var f *func() int = x.Get; return f() }` the method value is
  rejected with "cannot access field on this type", while the call `x.Get()` is accepted.
- Cause: checkSelectorExpr (check/check_expr_access.bn) takes a method value only off a named type's method
  set (methodRecvBase) or, now, an interface value's; a type parameter has neither, and falls to the final
  error.  func.method-value.receiver ties `x.M` to the call `x.M()`, which a constraint method allows.
- Fix: type `x.M` for a type parameter x whose constraint has M as M's signature (no receiver, `Self`
  substituted as the constraint call does); each instance's body then has a concrete receiver, a named type's
  method value (genMethodValue) -- check what IR-gen reads for the instance's selector.  Tests: a conformance
  test with a pointer, a value and a managed type argument, and the generic body's check.

### A method call through a pointer to a type parameter is "cannot access field on this type": `p.Get()` with `p *T` or `@T` — 🟡 IN PROGRESS (claimed 2026-12-07, work-6, self-drive batch); was 🔴 OPEN (a valid program rejected; found 2026-12-07, work-6, probing method values of a type parameter; pre-existing, the same with a bnc built without that change)

- Symptom: in `func viaPtr[T Getter](p *T) int { return p.Get() }` (Getter declaring Get) the call is rejected
  with "cannot access field on this type", and so is `p @T`; `(*p).Get()` is accepted and runs.  The method
  value `p.Get` is rejected alike, as func.method-value.receiver ties it to the call.
- Spec: func.method.auto-deref -- `x.M()` looks one level through a pointer or managed wrapper for the receiver
  base, here the type parameter T, whose constraint has Get (gen.mono.constraint-call).
- Fix: look through one pointer level to a type parameter where the checker takes a constraint call and a
  constraint method value, so `p.M` reads as `(*p).M`; check what IR-gen reads for the instance's selector (its
  receiver a pointer to the type argument).  Tests: conformance with `*T` and `@T`, a pointer and a value type
  argument, the call and the method value.

### REPL: a capturing `*func` a prompt statement stores in a session variable dangles once the statement ends, and calling it panics the VM — 🔴 NEEDS DECISION (a VM panic at the prompt; found 2026-12-07, work-6, review of the interface method-value change; pre-existing, also for named types' method values)

- Symptom: at the prompt, `var pm @M = box(M{v: 3})`, `var f *func() int = pm.Get`, then `f = pm.Get` and
  `testing.Println(f())` panics: `vm: TrampolinePacked: data is not a VM closure record`.  The `var` form works.
- Cause: a method value's (or capturing function literal's) closure record lives in the frame of the code
  that makes it (func.closure.allocation); a prompt statement runs in a frame of its own, which has ended when
  `f` is called, while a prompt `var`'s initializer is a package-level initializer, whose record is static.
  By the spec the call is a raw `*func` outliving its frame -- the program's error -- but the VM panics.
- Decision: a prompt statement's closure records could live as long as the session (as a prompt `var`'s do:
  they are made once per statement typed), which makes the prompt read as one program's top level; or the
  VM could report the dead record as such.  Recommendation: the session lifetime, since a statement at the
  prompt cannot otherwise keep a method value it makes.

## Cross-mode interface dispatch & compiler/interpreter interop

### interp: `Value.AsInt` / `AsInt64` read a whole word from a narrow Value -- past its `Bytes` and with no extension: an int8 result reads as junk — 🔴 OPEN (major: a silent wrong value and a read past a heap buffer; found 2026-12-08, work-6, review of the batch's narrow-argument change; pre-existing)

A scalar Value's `Bytes` hold its type's size (unmarshalResults, interp/runfunc_typed.bn: 1 byte for an int8 result),
but `AsInt` (interp/value.bn) reads a host word through `*int` from `&v.Bytes[0]`, and `AsInt64` eight bytes: for
`func m() int8 { return -3 }`, `RunFuncTyped` then `r[0].AsInt()` reads the byte 0xfd and seven bytes past the buffer,
never -3.  interp.bni documents both as reading "a scalar Value's payload".  Fix: read min(len(v.Bytes), word) bytes
(eight for AsInt64) and extend them by v.Typ as marshalArgs extends an argument (sign for a signed integer type under
its wrappers, zero otherwise); a unit test of an int8, an int16, a uint8 and a named int8 result read by both.

### The VM's function-value dispatch: a slot count past 16 bits wraps, bytecode calls a destructor handle through call_packed, and a release runs another VM's destructor here — 🟡 IN PROGRESS on (1) (claimed 2026-12-07, work-7/session ff6d76c5, self-drive batch 2); was 🔴 OPEN 🟢 LOW (latent; found 2026-12-07, work-7, review of the call_packed spec text; from reading, not run)

(1) A bytecode call of a function value or an interface method packs its user arguments' slot count into the
low 16 bits of the instruction's Imm, under the argument-interface-layout index at bits 16-25 (packFuncValueImm,
packIfaceMethodImm in pkg/binate/vm/vm_crossmode_ret64.bn), and nothing checks that the count fits: a call
whose arguments take 65,536 slots or more (one or two each, argSlots) reads back the count mod 65,536 and a
layout index with the count's high bits in it -- the wrong arguments, silently.  Fix: lowering stops loudly on
a count that does not fit.
(2) Bytecode `_call_dtor` / `_call_free_fn` lower to OP_CALL_HANDLE, run as BC_CALL_FUNC_VALUE
(pkg/binate/vm/lower_call.bn), which calls the handle's slot 2, call_packed.  The LLVM backend's
closure-environment destructor triple puts its slot-1 shim in slot 2 too (codegen/emit_funcvals.bn: "its slot 2
is never dispatched via call_packed"), so such a call would hand `(data, args, nSlots, retbuf)` to a function
taking `(data, object)`.  Only the runtime's RefDec calls `_call_dtor`; whether it ever runs as bytecode, which
would make this reachable, is not checked.  Fix: give the destructor triple a packed twin, or show that no
bytecode calls one and say so where the triple is emitted.
(3) Bytecode's release of an object whose count reaches zero (execRefDecZeroDtor, pkg/binate/vm/vm_exec_refdec.bn)
runs a destructor handle whose data word's record has the VM closure kind tag as a call in this VM, by the
record's function index, without checking that the record's VM word names this VM (`rec[1] == vm`), as the
function-value fast path (vm_funcvalue_fastpath.bn) and call_iface_host.bn do: another VM's destructor handle
would run the wrong function.  Whether one can reach it (e.g. an interface value whose vtable another VM built,
released by bytecode here) is not checked.  Fix: check the VM word, and call another VM's handle through its
`vtable.call`.

### Compiled code can call a bytecode function value of at most seven argument words — 🟡 IN PROGRESS (claimed 2026-12-07, work-3; DECIDED 2026-12-07 (user: "(d) seems fine"), after (a) turned out wrong on macOS arm64: (d)); was NEEDS DECISION (raised 2026-12-07, work-3, self-drive batch 2: the trampoline arity fix makes the limit loud; how to lift it is a design choice)

The trampolines a compiled caller reaches through a VM function value's call slot (TrampolineScalar /
TrampolineScalar64 / TrampolineAggregate, pkg/binate/vm/vm_trampoline.bn) take `data, a0 .. a6`.  A callee whose
user arguments take more words stops the program (closureArgv's vmPanic, the fix of the MAJOR "compiled code
calling a bytecode function value silently drops every argument word past the seventh") instead of running with
zeroes for the rest.  So a bytecode function of eight int arguments, or of four int64 arguments on a 32-bit host,
cannot be called from compiled code at all.  The other direction, a VM caller of an extern, carries up to 64 slots
(the cross-mode dispatch buffer).  Options:

- (a) **Wide variants (recommended):** three more trampolines carrying up to 63 user words, which ensureHandle
  (vm_funcvalue_handle.bn) selects for a callee of more than seven, so narrow callees keep the 7-word ones.  Each
  reads the caller's stack-passed words per the ABI, as the narrow ones already read a3 .. a6 on arm32 and a5, a6
  on x86-64; about 150 lines of parameter plumbing, and the limit becomes 63, loud past it.
- (b) **Per-architecture assembly entries** handing the Binate side the register-save and stack-argument areas:
  no limit, but pkg/binate/vm also runs as bytecode (the int-int lanes), where no assembly runs, so the nested VM
  would keep the 7-word trampolines.
- (c) Keep the 7-word limit, loud.

Decided 2026-12-07: (d).  The user first chose (a) ("(a) sounds fine"); reading the code then showed (a) reads
wrong values on macOS arm64: from the eighth argument word on, arguments go on the stack, and Apple's ABI packs a
narrow one (int32, int8, bool, float32, which keep their narrow type in the function-value calling convention) at
its natural size, so two int32s share one 8-byte word (clang probe, 2026-12-07), where a trampoline of `int`
parameters reads 8-byte slots.  (d), chosen instead (user: "(d) seems fine"): compiled code calling a function value
whose arguments take more than seven words calls its call_packed slot with the words packed in an array on its
stack, `(data, args, count, retbuf)` -- TrampolinePacked for a bytecode function, the packed shim `__shimP` for a
compiled one (the slot every interpreted call of a compiled function value already uses, any width).  No limit, no
stack decoding; a compiled call of a compiled function value that wide stores the words and the packed shim loads
them back.

Follow-ups, claimed with it (user, 2026-12-08: "take on 1-3 in a batch"; its item 1, the narrow-argument MAJOR, is
work-6's):
- Tests written for the native call site's stack arguments of a wide function-value or interface call now take
  the call_packed path and no longer reach that code: 1178, 895, 901, 931, 1652, 1259, 894, 718,
  regressions/iface-method-many-args.  The code stays live for calls of up to seven words that spill (x86-64
  words 6-7, arm32 words 4-7, aarch64 the last word of a call with a result buffer).  Add seven-word versions
  that spill there; the wide ones stay, as coverage of the packed path.
- Docs: ABI doc 03 §3.1 (a caller of more than seven words uses call_packed), §3.4 (the vtable is {dtor, call,
  call_packed}), §3.5 (TrampolinePacked, call_packed both ways, no seven-slot cap; the `_call_shim_*` bank
  description is stale); spec §19.5's tracked defect "a cap on the argument count of a cross-mode
  function-value call".

### Cross-mode slices of interface values: latent gaps around substituteSliceIfaceArgs — 🟡 IN PROGRESS (claimed 2026-11-21, work-1; user: "can you take on the low-priority work") 🟢 LOW (none reachable from the stdlib; found 2026-11-16, work-1, review of the argIsSliceOfRawIface fix)

Only a raw slice of raw interface values passed directly as an argument (a `...*any` / `...*I` pack or spread) has its
elements translated for a native callee.  Not translated: a slice of MANAGED interface values (`*[]@I`;
argIsSliceOfRawIface excludes it, though its elements are two words like a raw one's, so the same translation would
serve -- no library variadic takes one); a `*[]*I` nested in a by-value aggregate argument, or returned from a VM
function to native code (collectIfaceVtOffsets does not descend into slices).  The translation copies the backing when an
element carries a VM index, so a native callee that writes an element of such a spread does not write the caller's
(`func.variadic.spread` forwards the slice, no copy) -- in all three dispatchers (the extern, func-value and native
interface-method ones).

### A native package linked into a VM host but not injected misses its interface assertions on boxes the VM made — 🔴 OPEN (minor: a wrong run-time result, in a custom host only; found 2026-11-10, temp-5, review of the cross-mode interface-id fix; by reading, latent)

The VM binds a native package's interface identity markers (`__ifaceid.<J>`) to their native addresses only through
the descriptors of the packages a host injects (RegisterPackageSatEntries: the IfaceIds and SatEntries tables).  A
native package linked into the host but not injected -- e.g. a dependency of a custom-injected package, as cmd/bnld
injects pkg/binate/link without its dependencies -- can still receive a box the VM made of a bytecode type, through
an injected package's call.  If it asserts `x.(*J)` on it and no injected package's code or entries name J, the VM
keyed the box's `(T, J)` entry on its own marker, and native rt.SatLookup's fallback (satFallbackFn) misses.  With
the standard inject set it does not arise: of the packages the injected ones import, only pkg/stdx/slices is Binate
code linked in but not injected, and it makes no interface assertions.  Fix: register every linked package's
identity tables, not only the injected ones' -- reached the way rt reaches every package's satisfaction entries,
through the `__pkg_satfrag` graph from the host's root node (which would then need to carry the IfaceIds table too).

### `__init` dispatcher (+ other main-enumerated structures) assume whole-program enumeration — remaining blockers for opaque binary distribution — 🟡 OPEN

The **satentry-registry** whole-program-enumeration defect is **fixed** — decentralized into
the per-package `_pkg_satfrag` graph (all three phases landed; see the done log +
[`plan-rtti-decentralize.md`](plan-rtti-decentralize.md)), which also validated the
decentralized dependency-graph-of-fragments approach that
[`plan-stacktraces.md`](plan-stacktraces.md) reuses. But that fixed only ONE of Binate's
whole-program-enumeration points. Still open for full **opaque binary distribution** (a
closed-source `{facade.bni, bundle.a}` whose internal packages the consumer never names):

- **The `__init` dispatcher** (`__init_all`, built from `initPkgNames` over the driver's
  `ldr.Order`, `cmd/bnc/main.bn`) has the identical main-enumeration shape — a facade-hidden
  package's top-level initializers would be absent for an opaque-blob consumer, exactly as
  its satentries were before the PoC. Decentralize it the same way (the `_pkg_satfrag` graph
  is the template: a per-package init-edge graph walked at startup).
- **No wired/tested Binate-consumes-a-prebuilt-`.a` path** exists (`--library` targets C via
  `bn_init`, not Binate import). **Archive-inclusion trade-off (2026-08-22, `a7cfb5169`):** the
  dep-frag edges are no longer STRONG undefined refs — they are now WEAK-DEFINITION fallbacks
  (an overridable empty node) + a STRONG real node, because the strong undefined refs made a
  package's object un-linkable standalone (they broke `--pkg`/facade/partial links — the
  ffi-export e2e). The weak model is required for standalone linkability, but a weak ref does
  NOT drag its dependency's object out of a static archive the way a strong ref did. So the
  side-effect that satfrag strong edges *would* have force-included a satentries-only internal
  package's object from `bundle.a` is GONE. When the blob-consuming build mode is actually
  built, it must ensure ALL internal package objects are included by an EXPLICIT mechanism
  (e.g. link the whole archive / an inclusion manifest), not rely on satfrag edges as a
  side-channel. (This property was already "asserted-but-unverified" — no test ever exercised
  it — so nothing tested regressed; but the future mode must not assume it.)
- **A consumer compiling against a library's `.bni` alone** (seen 2026-10-07, work-3, while
  making a `.bni`-only package's vars extern): the consumer's module for the `.bni`-only package
  still defines that package's descriptor symbols (`__pkgname`, `__pkg_info`, `__pkg_funcs`,
  `__pkg_globals`, `__Package`, `__pkg_satfrag` — emit_pkg_descriptor.bn), duplicating the
  library object's; and its `bn_init` never calls the library's `__init` (`HasPackageInit` is
  false for the consumer's module), so the library's var initializers do not run.  Linking
  `main.o` + the consumer's other objects + the library's object, leaving out the consumer's
  module for the package, works today (a shared var reads the library's value).

### Package descriptors — Phase C (richer metadata) + VM extern auto-enumeration remain

The general per-package `reflect.Package` descriptor incl. the `Functions` table
(one `reflect.FunctionInfo` per exported func — Name / Sig / RetbufSize / ParamSlots
+ a function-value handle) is **delivered** for user packages across LLVM, all three
native backends, and the VM (record + coverage in `claude-todo-done.md`). What
remains:
- **Phase C — richer type metadata** ([`notes-package-introspection.md`](notes-package-introspection.md)):
  grow the descriptor beyond `Functions` to expose Types / Impls / Consts / Vars for
  user-facing reflection, plus fuller RTTI.
- **VM extern registration**: `RegisterStandardExterns` (`pkg/binate/interp/externs.bn`)
  still hand-registers the BUILTIN packages' native-runtime externs (rt runtime, lang
  RTTI) rather than auto-enumerating a cross-package registry. These externs are
  native-runtime injection (legitimately special), not the user-package interop table
  (done) — so re-evaluate whether full auto-enumeration is still the goal before
  pursuing it.

### Compiler/interpreter interop — MAJOR PROJECT — 🟢 substrate + descriptor + general Functions-table LANDED; Phase C + VM auto-enumeration remain

Dual-mode execution substrate is LANDED: shared-layout/refcount cross-mode interop, function values (`{vtable,data}` rep + shims + `dispatchCompiledFuncValue`), the `reflect.Package`/`__Package()` descriptor with a populated per-package `Functions` table (LLVM + all three native backends + VM, user packages included; `conformance/532`/`725`/`727` green), cross-mode dispatch coverage, and VM extern registration (`RegisterStandardExterns`, `pkg/binate/interp/externs.bn`).

Remaining (LIVE tracker is the "Package descriptors" entry above): Phase C richer type metadata / RTTI (Types / Impls / Consts / Vars); and — optionally — replacing the VM's hand-maintained `RegisterStandardExterns` builtin native-runtime injection with a cross-package auto-enumeration registry (re-evaluate: those externs are legitimately special, so this may no longer be wanted).

Dormant cross-mode func-value residual (folded in from the retired "Function values — residual follow-ups" entry): the one trampoline ARG shape not yet covered is **float args in V/FP registers** — nothing reaches it today (float scalars ride the integer banks; aggregate returns use `TrampolineAggregate`, ILP32 i64 returns use `TrampolineScalar64`, and >7 args fail loud by design, `17cfc16b`). Add a float-V-reg trampoline if/when a path actually needs it.

(Background/history archived in claude-todo-done.md.)

### `repl.Kernel` reshape (embeddable REPL → request/reply kernel) — Inc 1 ✅ LANDED; Inc 2/3/4 parked — 🟡 OPEN (2026-07-16)

`pkg/binate/repl` was reshaped from a line-push read-loop
(`Init`/`Step`/`ReplIO`) into a request/reply **`Kernel`** (`Execute` +
`IsComplete` + `KernelInfo` + `Complete`/`Inspect` + `RunReadLoop`; notices /
errors returned as `Result` DATA, not a sink). **Inc 1 is ✅ DONE & LANDED** on
`main` (`6910166f`..`6fa25ae5`, plus the e2e ordering-pin `f17ea5dc`) — verified
green (repl + cmd/bni unit tests, hygiene 17/17, `e2e/repl.sh` 56/0) and hardened
by a 3-lens adversarial review (which caught two land blockers, fixed pre-land).
Plan + full design: [`done/plan-repl-kernel.md`](done/plan-repl-kernel.md).

Remaining increments (all parked, none started):

- **Inc 2 — `Complete`** (tab-completion) and **Inc 3 — `Inspect`**
  (introspection): ⏸ DEFERRED (2026-07-16, user: not needed currently) — the
  interface stubs stay. Both need NEW `pkg/binate/types` API (a **shared,
  BUILDER-tree** package): a `Scope`-enumeration API for `Complete`, and `Symbol`
  doc/signature retention for `Inspect`. That shared-package API is a design
  decision to settle before starting either.
- **Inc 4 — result display** (`Result.Display`, the `Out[n]` value echo): future
  — needs a new `pkg/replprint` pretty-printer (was gated on interfaces+generics,
  which have landed).
- **Evaluated-code output / stdin capture** — deferred to package-impl injection
  (`done/plan-repl-kernel.md` Decision #4); untouched. Full side-effect capture is
  impossible in general.

## VM runtime faults & the rt.Exit/abort/panic paradigm

### VM user-code faults — residual follow-ups (Plan 2 core is DONE) — 🟡 OPEN

Plan 2 (`rt.Abort`/`rt.Panic`) made all six VM user-code faults (bounds / divide /
shift / nil-deref / stack-overflow / call-through-nil) RECOVERABLE — the host
(REPL / test-runner / embedder) survives a bad interpreted program while compiled
code stays fatal.  Core landed (Plan 1 primitives; Inc 1/2a/2b/3 cleanup-pad
unwind; nil-deref N1–N3 last, `de9a7c05`); see claude-todo-done.md and
[`plan-rt-abort-panic.md`](done/plan-rt-abort-panic.md).  Still open:

- **Native-extern SIGSEGV is unguarded (filed 2026-06-30).** A bad-pointer deref
  inside a NATIVE EXTERN called from the VM (e.g. handing a wild pointer to
  `rt.Refcount`) SIGSEGVs the VM host with no guard — it is not one of the six
  guarded VM user-fault sites, and there is no signal handler in `pkg/binate/vm` /
  `cmd/bni` / `rt`.  Recoverable faults stop at the outermost `execLoop`; a fault
  under a live native callback stays fatal (mid-callback gate, needs heap frames),
  so this native-extern boundary needs a host signal handler to be recoverable.
- **Route panic / `runtime error:` / VM diagnostics to stderr (fd 2)** — deferred
  out of Plan 1 (infra exists: `bootstrap.Write(fd)`, `bootstrap.STDERR = 2`); a
  real behavior change for anything scraping them off stdout.
- (Separately filed under MAJOR: the re-entrant-`execFunc` fault-swallow.)

## 32-bit-host toolchain: IR constant width & VM machine word

### Baremetal console output is unwired — `os.Stdout` is an empty `@File`, so `fmt` is silent; make it PLUGGABLE — 🔴 NEEDS DECISION (found 2026-09-18)

On bare metal, `impls/stdlib/pkg/std/os/os_baremetal.bn` defines `os.Stdout` /
`os.Stderr` as EMPTY `@File` handles ("a bare-metal target has no standard
output"), and baremetal `File.Write` unconditionally fails (no filesystem).  So
anything writing through `os.Stdout` — notably `fmt.Print*`, which the generated
`bnc --test` runner uses for its RUN / PASS / FAIL / summary lines — is silently
dropped.  A baremetal unit-test run therefore emits NO diagnostic output; only the
process exit code is observable.  This actively bit: a plain filesystem-test
failure in `pkg/binate/native/arm32` looked like a mysterious "memory leak"
because the failing test's message was invisible (see
[claude-todo-done.md](claude-todo-done.md), landed `7cdc667a4`).

By contrast `testing.Println` works on baremetal: it goes through
`testing/sys.WriteStdout`, whose baremetal impl (`sys_baremetal.bn`) calls
`semihost.SemihostWriteChar` (SYS_WRITEC) directly, bypassing `os.Stdout`.

Goal (owner-directed): wire baremetal `os.Stdout`/`os.Stderr` to a console in a
PLUGGABLE way — there are many baremetal configurations and the console sink
differs: semihosting SYS_WRITEC (what `qemu -semihosting` exposes), a
memory-mapped UART / serial console (e.g. PL011 on `qemu -M virt`), or genuinely
nothing.  The board/target should select the sink; `os.Stdout` routes to it
rather than being hardcoded empty.  `testing/sys` (target-gated WriteStdout) is a
partial precedent but is testing-specific and bypasses `os.Stdout`; the general
fix is an os-level console abstraction that `fmt` (via `os.Stdout`) also flows
through.

Decisions to settle: is `os.Stdout` a console-writer type rather than a `@File`?
How is the sink selected per board — a `#[build]`-gated `os_baremetal_<board>` (as
existing target gating does), or a runtime-registered writer the crt0 / board
init installs?  Support both semihosting and a real UART.  Once wired, the
`--test` runner's fmt output becomes visible on baremetal (exit-code-only runs
become name+message diagnostics).
Recommendation (work-3, 2026-10-06, self-drive triage): a runtime-registered console writer that the
board / crt0 installs (semihosting by default under `qemu -semihosting`), with `os.Stdout` / `os.Stderr`
writing through it — one image can then target several boards.  Needs the user's call on the questions
above.

### `data_pkg_descriptor.bn` header/slice-width conflation — 🟢 LOW (non-urgent cleanup)
The `GetTarget().IntSize` "footgun" was a MISDIAGNOSIS and the native-accessor header reads
were switched to `ManagedHeaderSize()` (main `581216d9`) — see [claude-todo-done.md](claude-todo-done.md).
Residual: `data_pkg_descriptor.bn` (IR-gen phase) still uses one int-sized `w` for BOTH the
managed-header words (pointer-sized) AND slice lengths (int-sized) — a documented "assumes
PointerSize==IntSize" conflation, harmless on every shipping ABI. Untangle header (→
`ManagedHeaderSize`/ptrSize) from slice-length (→ IntSize) only if a wide-int ILP32 ABI is targeted.

**Do NOT mistake this for a quick width-swap.** Two reasons it stays deferred, not just small:
(1) **Untestable until a `ptr≠int` target exists** — every current ABI has PointerSize==IntSize
(LP64 8/8, ILP32 4/4), so the emitted bytes are byte-identical before/after on every backend and
mode; no test can distinguish a correct fix from a buggy one, and this is a memory-layout contract
(both backends emit it, `reflect.Package` readers consume it) — the worst place for a silent,
unverifiable error. (2) **A correct version needs explicit padding, not just widths** — the payload
is four raw slices `{data: ptr, len: int}`; when `ptr≠int` each `len` no longer fills to the next
pointer's alignment, so `DataZero` padding terms are required between `len` and the next `data` (the
current flat-`DataTerm` sequence emits none, relying on `2*w` spacing). Do it WHEN a wide-int ABI is
built, together with a test that exercises `ptr≠int` (the only thing that validates it).

## Slimming `pkg/bootstrap`; C interop (`__c_call`)

### Eliminate the last C runtime shim + native syscall allocator (libc-free) — 🟡 OPEN (future)

`runtime/binate_runtime.c` + the native-test stub `native_test_stubs.c` are
deleted (`6f58f32fd` / `53fe13137` — see the done log); bnc links no C runtime
(pure-Binate `pkg/builtins/rt` + `startup`). Residual goals of the now-archived
[`done/runtime-abstraction-plan.md`](done/runtime-abstraction-plan.md) (Phase 3;
steps 3.1–3.3 shipped, the rest delivered via a different architecture — `rt_stubs.c`
gone, `pkg/rt` calls libc via `__c_call`, entry-point at `startup._entry` `c4607a71`,
libc/baremetal impls split). Follow-ups:
- **Retire the `--runtime` no-op.** bnc still *accepts* `--runtime` (its file is
  never linked; its dir only anchors the bare-metal crt0.s/semihost.s/linker
  script via `dirOf(--runtime)`), and every runner/e2e/build script +
  `binate-paths --runtime` still passes/emits one — because the pinned BUILDER
  (`bnc-0.0.12`) REQUIRES a real `--runtime` file to link and links its own
  bundled one. Once `BUILDER_VERSION` is bumped to a bnc built from `6f58f32fd`
  (no `--runtime` requirement), drop the flag (bnc `RuntimePath` + parse), the
  `binate-paths --runtime` selector + `BINATE_RT`, and all runner/e2e/build
  `--runtime` args — and migrate the bare-metal crt0.s/semihost.s/baremetal.ld
  delivery off `dirOf(--runtime)` to a flag-free anchor (primaryRoot +
  `runtime/baremetal_arm32`, or `--link-after-objs`).
One goal remains genuinely unbuilt:
- **Native syscall allocator for bare metal** — step 3.7's optional pure-Binate /
  syscall-backed allocator so a truly libc-free bare-metal image (no `__c_call`
  into libc) can allocate. Matters most for the native-arm32 bare-metal path.

### `pkg/std/os/process` — v1.1 residual: exec-failure precision — 🟡 OPEN (low, post-1.0)

The `bootstrap.Exec` → `pkg/std/os/process` migration is **fully landed** (Phase A
`0d0b3a62`, Commit 3 `786f8feb`, Commit 2 `62b4a828`, Commit 4 `91f56d47`; see the
done log — `bootstrap.Exec` is gone from the tree). Remaining is a v1.1 quality
gap (design §6): a `+x` non-executable/bad-format file passes the parent-side
`sys.Accessible` (`access` X_OK) check, then execve fails child-side and surfaces
as the child's `_exit(127)` rather than a typed start error; a self-pipe (write
end `O_CLOEXEC`) would report the exact errno. Also `access(X_OK)` accepts a
searchable directory.

### aarch64-linux **native** conformance mode (e2e for the aarch64 ELF relocs) — 🟢 MODE LANDED (`e8c99290`, 2026-07-09); residuals below

The native aarch64 **ELF** data + GOT relocations (`ADD_ABS_LO12_NC`,
`LDST64_ABS_LO12_NC`, `ADR_GOT_PAGE`, `LD64_GOT_LO12_NC`) landed in `9e866a43`
— fixing a MAJOR silent-`R_AARCH64_NONE` miscompile (see `claude-todo-done.md`)
— were clang-byte-verified (`objdump`) + unit-tested but **not link+run-verified**.
The `builder-comp_native_aa64_linux-comp_native_aa64_linux` mode (`e8c99290`)
now closes that: gen1 compiles each test `--backend native --target aarch64-linux`
and runs it under qemu-aarch64 on the x86_64 CI runner (`gcc-aarch64-linux-gnu`
cross-libc + `qemu-user-static`), analogous to the x64-linux `builder-comp_native_x64`
runner. It exercises the aarch64 ELF path — and the `__c_global` §5b GOT lowering
— end-to-end. Wired **experimental** (continue-on-error) in
`.github/workflows/conformance-tests.yml`.

**Residuals (🟡 OPEN):**
1. **First-CI-run triage — 1st pass done, awaiting a clean run.** The debut run
   (push `e8c99290`) reported 492 pass / 2203 fail, but ~all failures were one
   runner bug — `qemu-aarch64-static: Could not open '/lib/ld-linux-aarch64.so.1'`
   (dynamically-linked binaries; qemu-user looked for the loader on the host, not
   the cross sysroot). Fixed by `QEMU_LD_PREFIX=/usr/aarch64-linux-gnu` in the
   runner (`2f97732b`), mirroring arm32_linux. The NEXT CI run is what shows the
   aarch64 native backend's real pass/fail once the loader resolves → then compute
   the xfail set / fix real bugs → drop `experimental` once green. Not runnable on
   the macOS dev host (no aarch64-linux cross-libc / qemu).
2. **Native arm64 runner via a cross-compiled `linux-arm64` bundle (option 1) —
   🟢 plumbing + release-wiring LANDED, `linux-arm64` bundle now PUBLISHED
   (first shipped by `bnc-0.0.14`); awaiting a native runner.**
   Done: `build-{bnc,bni,bnas,bnlint,bnfmt}.sh` + `make-bundle.sh` gained a
   `--target`/non-host-`--platform` cross-compile path (`ec421c0b`) — Stage 1
   (BUILDER→gen1) stays host, Stage 2 cross-emits — and `release.yml` gained a
   `linux-arm64` matrix row that cross-builds on the x86_64 runner via the
   existing `bnc-0.0.10-linux-x64` BUILDER + `gcc-aarch64-linux-gnu` (`b32c53c9`),
   breaking the chicken-and-egg. Validated end-to-end on macos-arm64→macos-x64
   (Rosetta), guarded by `e2e/cross-compile.sh`. The `bnc-0.0.14` release is the
   first to publish the `linux-arm64` bundle — its `Build (linux-arm64)` matrix
   row cross-built and attached it. **Remaining (🟡 OPEN):** a native
   `ubuntu-*-arm` conformance runner (fetch-builder pulling the arm64 bundle)
   could replace the current qemu-aarch64 mode from residual (1)'s
   `builder-comp_native_aa64_linux`.

### Annotations & C function interop — `__c_call` DONE; residual is the `#[link]` companion — 🟡 OPEN (low)

**Option E (`__c_call` intrinsic) was chosen (form E2) and is ✅ DONE & SHIPPED**
(incl. native variadics; `done/plan-c-call.md` = "COMPLETE, 2026-06-02"). Call sites use
`result = __c_call("write", int32, cast(int32, fd), buf, len)` — C symbol name +
explicit return type + args already in the Binate types matching the C ABI, reusing
the backends' platform-C-ABI lowering (no C parsing, no `bn_` mangling). It is in
production across `pkg/builtins/rt` + `pkg/std/os` (open/read/stat/readdir/errno…),
retiring `pkg/bootstrap`'s hand-written C wrappers as intended. The general `#[…]`
annotation syntax also landed (as `#[build(…)]`). Options A–D and the E1
(C-prototype-string) form were rejected — see `done/plan-c-call.md` / git for that history.

**Chose NOT to build: the `pkg/c` C-types alias package** (`C_int`/`C_long`/
`C_size_t`/…). Call sites open-code the Binate↔C scalar correspondence directly
(`int32`, `*uint8`, `uint`, …). Revisit only if that open-coding becomes a real
maintenance pain. (`__c_call` stays compiled-mode-only; interpreted-mode use is a
frontend error — VM/dual-mode FFI dispatch is a separate deferred item.)

**Residual — the companion `#[link]` link-requirement annotation (sketch, NOT
built).** `__c_call` makes a C symbol *callable*; a complementary annotation would
make it *resolve at link time* — declare at the source level (most naturally in the
`.bni`, since the link requirement is part of the package's contract) that a package
needs some C library linked, so the driver adds the flag automatically instead of
every consumer passing `--cflag -lm` / `--link-after-objs` by hand. Prior art: Rust
`#[link(name="m")]`, Go cgo `#cgo LDFLAGS`, MSVC `#pragma comment(lib,…)`. Natural
shape `#[link("m")]` (optional `static`/`dynamic`/`framework` kind). This is the
first real payoff of the general annotations feature. Open wrinkles:
- **Transitivity** — propagate + dedup declared libs through the import graph (hook
  the loader's `ldr.Order` walk + the driver's `clangArgs` assembly).
- **Link ordering** — static archives supply only symbols referenced by *earlier*
  inputs, so aggregated `-l` entries need correct placement vs the `.o`s + runtime
  (the driver already does this for `linkAfterObjs`).
- **Platform-conditionality** — a `libm` dep is meaningless on bare-metal and
  `framework` kind is macOS-only, so the annotation likely needs target-qualification
  (ties into the C-free principle: it should evaporate on freestanding targets).
- **Static-spec portability** — `kind=static` is messy to express portably (GNU ld
  `-l:libfoo.a` / `-Wl,-Bstatic`; macOS `ld` has neither) → per-platform driver
  lowering or a full-path escape hatch.
- **Search paths** — keep the annotation name-only (`-l`); leave `-L<dir>` to flags.

### FFI export (`#[c_export]`) — post-MVP follow-ons (core + entry-move landed) — 🟡 OPEN

The outbound C-interop core landed (see claude-todo-done.md): `#[c_export("name")]` +
alias emission (Phases 2/3), `bnc --library` + `bn_init`/`bn_entry` (Phase 5a), and the
entry-move (`startup._entry` replacing `binate_runtime.c`'s `main` — the design's
`platform_init` package, renamed `startup`; Phase 6).  Design:
[design-ffi-export.md](design-ffi-export.md); roadmap:
[done/plan-ffi-export-detailed.md](done/plan-ffi-export-detailed.md).  Remaining follow-ons (all
post-MVP, none started):
- **Header generator** (Phase 7): emit a C `.h` for a facade's `#[c_export]` surface (a
  new `pkg/binate/codegen/emit_c_header.bn`).  Deferred at MVP — the C consumer
  hand-writes the small header for now.
- **Trivial-forward → symbol-alias optimization** (§3.4): a signature-preserving
  `#[c_export] func bar_(x) R { return foo.Bar(x) }` should lower to a symbol alias
  (`bar` = `foo.Bar`'s mangled symbol) / tail thunk, not a real call frame.
- **Merge build mode** (§3.6): co-link separately-built libraries without a `bn_init`
  collision.
- **Signature lint** (Phase 9, optional): a bnlint rule flagging C-unusable
  `#[c_export]` signatures (e.g. func-value params needing the trampoline).

The design's Phase 8 (baremetal linker-placement annotation) is NOT an FFI-export
concern — it is a linker-placement problem, tracked in [plan-linker.md](plan-linker.md).
The `--library` end-to-end (`check_library`) un-skip is in the entry-point-move
follow-ups above (blocked on the shim relocation, not `main`).

## Build constraints (`#[build(EXPR)]`)

### Build constraints (`#[build(EXPR)]`) — deferred follow-ups (arch/os MVP landed) — 🟡 OPEN
The `#[build(EXPR)]` arch/os MVP is landed at all four granularities (file / decl / import / `.bni`),
host-default config overridable per `--target`, through `c7249552` (conformance 731/733/735/736/737/746/747);
full design in [`plan-build-constraints.md`](plan-build-constraints.md), archived in
[claude-todo-done.md](claude-todo-done.md). Still deferred (none started):
- Vocabulary beyond arch/os: `triple` / `backend` / `libc` / `ptrsize` / `version` with `is` / `at_least` / `at_most`.
  (The **`version`** slice is now designed + planned — see the dedicated entry below.)
- `bnlint --target`; main-module gating; migrating the `impls/` duplicate trees onto constraints.
- The separate inline-asm (`#[asm]`) doc that composes with this substrate.

## Standard library — pkg/stdx/fmt

### fmt Printf — residual verb/flag gaps + two inert latent edges — 🟡 OPEN

Printf/Sprintf/Fprintf are complete for the common path — the verb-directed core,
width/precision/flags, `#`/string-hex/`*`/`%q`, and custom `lang.Stringer`
formatting all landed (see the done log). What's left: small verb/flag gaps (below),
plus two inert latent edges carried over from the struct-reflection layer.

Struct/default reflection (`%v`/`%+v` of an aggregate without a `String()`) is also
complete (per-phase summary in `claude-todo-done.md`). Two genuinely-inert deferred
edges remain from it — both confirmed unreachable in an adversarial review, so
nothing renders wrong today; tracked only so they aren't forgotten:
- A `readonly`-bearing anon-struct FIELD's assert-identity would use the stripped
  form (`mergeQualifiedReadonly` doesn't recurse struct fields).  Inert because
  anon-struct assert TARGETS are parser-rejected, so anon-struct record identity is
  used only for fmt rendering, where `readonly @[]char` and `@[]char` render alike.
- `mangleTypeArg`'s struct arm gates on the `__anon_` prefix while `typeNameImpl`'s
  anon arm also accepts an EMPTY name; an empty-name struct reaching `mangleTypeArg`
  would fall to the (linker-unsafe) named leaf.  Unreached — IR-gen always stamps
  `__anon_<N>` before mangle time.  A one-line defensive gate alignment would close it.

Still deferred (small verb/flag gaps — all render as visible error verbs /
documented divergences, never silently):

- **`+`/space sign flags on `%v` of a number** — `% v` of 7 is `7`, Go ` 7`; apply
  the sign in `emitDefault` (needs to detect a numeric arg + its sign).
- **`#` on a FLOAT** — `%#g` keeps trailing zeros (`3.00000`), `%#.0f`/`%#.0e`
  keep the decimal point (`3.`); currently `#` is ignored for floats.
- **`%#q`** → Go uses raw-string backquotes (`` `hi` ``); Binate stays `"hi"`.
- Some **malformed formats** differ from Go — a bare `%.` (precision, no verb)
  renders `%!(NOVERB)` where Go treats the `.` as a bad verb (`%!.(...)`).
- **Error-verb internal padding** — `%8d` of a string is `%!d(string=hi)`; Go pads
  the value inside (`%!d(string=      hi)`).  Niche; the error is still visible.
- Consider `%p` (pointer), `%U` (unicode), `%+v`/`%#v` — only if a use appears.

(NB: not a bug — Binate's `-0.0` LITERAL is a genuine negative zero, so `fmt`
signs it exactly as Go signs a real `math.Copysign(0,-1)`; Go constant-folds the
`-0.0` literal to `+0.0`.  A language constant-folding difference, not a fmt one.)

Tests: unit tests `fmt_printf_test.bn` + `fmt_printf_fields_test.bn`, conformance
`1135_fmt_printf`.

### `lang.Stringer` returns `@[]char`, but every string producer returns `@[]readonly char` — 🟡 OPEN (2026-08-02)

`Stringer.String()` is declared to return `@[]char` (mutable), while the natural
ways to produce the result all hand back `@[]readonly char`: `fmt.Sprintf`,
`fmt.Sprint`, and `strings.Builder.String()`.  So the idiomatic implementation

    func (p *readonly point) String() @[]char {
        return fmt.Sprintf("(%d,%d)", p.x, p.y)
    }

does not compile (`cannot assign @[]readonly uint8 to @[]uint8`), and the
implementer has to write `cast(@[]char, fmt.Sprintf(…))` — casting `readonly`
away from a slice that was freshly allocated for them.  That is sound here, but
it is exactly the cast that is *unsound* elsewhere (dropping `readonly` from a
view of static or shared data), so teaching it as the standard way to implement
Stringer is bad.

**Sharper as of bnc-0.0.14**, which tightened `cast`: dropping element-level
`readonly` is no longer a `cast` at all (§8.3 `conv.readonly` — "another live
handle may rely on the `readonly` view's immutability"), so the workaround above
now fails to compile with *"cast cannot drop element-level readonly … use
unsafe_cast (§8.7)"*. That leaves an implementer two choices, and both are bad:
reach for **`unsafe_cast`** — an unverifiable conversion, in the one interface
every printable type implements — or **copy the bytes** into a fresh `@[]char`
purely to satisfy the signature. The friction is no longer cosmetic; the language
now actively forbids the cheap way out.

Options: **(a)** change `Stringer.String()` to `@[]readonly char` — a rendering
is a value the caller only reads, and `@[]char → @[]readonly char` is implicit,
so an impl that still returns a mutable slice keeps satisfying it (what breaks is
a *caller* holding the result as `@[]char`); **(b)** have the producers return
`@[]char`; **(c)** keep it and document the cast.  (a) looks right, but it is a
signature change in `pkg/builtins/lang` that every implementer sees — user's
call.  Found while writing the standard-library example series in
binate/examples.

---

## Conformance matrix generators — port to Binate (dogfood)

### Port the `conformance/gen-*.py` matrix generators to Binate — 🟡 SCOPED, not started (2026-07-17)
Rewrite the 15 `conformance/gen-*.py` generators (~4,270 LOC) as a self-hosted
Binate tool, retiring the Python — every generator's docstring already flags
this as the intended end state. Full plan (strategy, tiers, phases, verification
discipline, the two float-rendering traps): [plan-genmatrix-port.md](plan-genmatrix-port.md).
Chosen approach: **C→A** — incremental, byte-diff-gated per generator,
converging on full dogfood. New `pkg/conformance/gen` genlib + `cmd/genmatrix`;
run under the **bundled (CHECK_TOOLS) `bni`** (no build step). Gated on two
external deps: `os.MkdirAll` landing in the tree (being implemented separately),
and a CHECK_TOOLS bundle whose injected `os` ships it (bump `CHECK_TOOLS_VERSION`
after it lands; interim runner is a from-tree `bni`).

## bnas (self-hosted assembler)

### bnas lists an `ltmp0` symbol for `.` in x86-64 Mach-O data and relocates `.uint32 .` against it, where clang relocates against the section — 🔴 OPEN (minor: a symbol table differing from clang's; found 2026-12-07, work-6, a review's probes of the alias-redefinition change; pre-existing)

On x86-64 Mach-O, `nop` / `.uint32 .` lists a local `ltmp0` at the section's start and an extern
X86_64_RELOC_UNSIGNED against it; clang lists no `ltmp0` and makes a section relocation against `__text`.  `nop` /
`A = .` / `.uint32 A` lists `ltmp0` beside A (clang: A alone, the relocation against A in both).  The linked words
agree.  Fix: to trace -- where the label made for `.` becomes a listed symbol on x86-64 Mach-O -- with a symtabCase
of both forms.

### bnas x64: `_GLOBAL_OFFSET_TABLE_` is a plain symbol, where GNU as and clang read it GOT-relative -- an immediate's value differs silently — 🟡 IN PROGRESS (claimed 2026-12-07, work-2's 2026-12-07 self-drive batch (user: "roll it in with another self-drive batch (of 10 total?)"), user: "take on the new major next"); was 🔴 OPEN MAJOR (found 2026-12-07, work-2, adding bnld's GOTPC32)

GNU as and clang read a reference to `_GLOBAL_OFFSET_TABLE_` as the GOT's address relative to the
field (the i386 PIC idiom): RIP-relative (`lea rbx, [rip + _GLOBAL_OFFSET_TABLE_]`, `+ 8`, `cmp
dword ptr [rip + _GLOBAL_OFFSET_TABLE_], 5`) it is R_X86_64_GOTPC32 with the addend bnas gives its
PC32 (the same value once linked); as an immediate it is GOTPC32 with the field's offset in the
instruction added (`mov eax, offset _GLOBAL_OFFSET_TABLE_`: +1), and `movabs r11, offset
_GLOBAL_OFFSET_TABLE_` -- the large code model's PIC prologue -- R_X86_64_GOTPC64 (+2): the GOT
relative to the instruction.  bnas reads the name as any symbol's, so those immediates are
R_X86_64_32 / R_X86_64_64, the GOT's absolute address: the same source assembles to a different
value, with no error.  The two tools differ on an absolute memory operand (`mov rax,
[_GLOBAL_OFFSET_TABLE_]`: clang GOTPC32 +4, GNU as +0) and a call (`call _GLOBAL_OFFSET_TABLE_`:
clang GOTPC32, GNU as PLT32), which needs deciding.  Fix: write these relocations as both tools do
(the ELF writer knows the symbol's name), a test per form against their objects; bnld then needs
R_X86_64_GOTPC64 (GOT + A - P), beside the GOTPC32 the x86-64 GOT change reads (not yet landed).
Probes: Apple clang 21 (x86_64-linux-gnu) and GNU as 2.46, Intel syntax.

### bnas and bnld x64: the large code model's relocation operators -- `@GOTOFF`, `@GOT`, `@PLTOFF`, `@GOTPLT` on a 64-bit immediate -- and a symbol minus a label as an immediate are rejected — 🟡 IN PROGRESS (claimed 2026-12-07, work-2's 2026-12-07 self-drive batch (user: "roll it in with another self-drive batch (of 10 total?)"); found 2026-12-07, work-2, probing the `_GLOBAL_OFFSET_TABLE_` MAJOR)

clang and GNU as (Intel syntax) take `movabs rax, offset x@GOTOFF` (R_X86_64_GOTOFF64), `@GOT` (GOT64)
and `@PLTOFF` (PLTOFF64), the large code model's (`-mcmodel=large -fPIC`) data and call references; GNU
as also takes `@GOTPLT` (GOTPLT64), which clang rejects ("invalid variant").  bnas rejects each ("an
immediate takes the thread-local offsets @TPOFF and @DTPOFF").  GNU as also takes a symbol minus a
label as an immediate -- `movabs r11, offset x - l` (R_X86_64_PC64 x plus the field's distance from l),
`mov eax, offset x - l` (PC32), and the large model's PIC prologue `movabs r11, offset
_GLOBAL_OFFSET_TABLE_ - l` (GOTPC64) -- as clang's AT&T parser does, with the same relocations;
clang's Intel parser rejects them ("cannot use more than one symbol in memory operand"), and so does
bnas ("a difference of locations in different sections or atoms is not a number").  bnld has none of
GOTOFF64, GOT64, PLTOFF64, GOTPLT64 or GOTPC64.  Fix: the operators and the differences in bnas, as GNU
as writes them, and the relocations in bnld as lld computes them, a static link of each tested.
Probes: Apple clang 21 (x86_64-linux-gnu), GNU as 2.46.

### bnas and bnld arm32: the PIC operators `(GOT)`, `(GOTOFF)`, `(GOT_PREL)` are rejected, and bnld has no arm32 GOT — 🟡 IN PROGRESS (claimed 2026-12-07, work-2's self-drive batch, with the TLS series' stage 4 (plan-tls.md); was 🔴 OPEN, found 2026-12-07, work-2, probing the `_GLOBAL_OFFSET_TABLE_` MAJOR)

clang takes `.word x(GOT)`, `.word x(GOTOFF)` and `.word x(GOT_PREL)` (R_ARM_GOT32, the slot's offset
from the GOT; R_ARM_GOTOFF32, S + A - GOT; R_ARM_GOT_PREL, the slot relative to the field), the
operands of arm32's PIC code (GCC's `-fPIC`); bnas rejects each ("unexpected token after the
directive's operands").  bnld has no arm32 GOT slots and links none of these relocations (only
R_ARM_BASE_PREL, the GOT's start relative to the field, from the `_GLOBAL_OFFSET_TABLE_` work).  The
operators share the `(...)` syntax of the TLS series' stage 4 (plan-tls.md: `(TPOFF)`, `(GOTTPOFF)`,
...), and the slots its stage 6 (initial-exec's arm32 GOT slots).  Fix: the operators in bnas, as
clang writes them (GNU as's where clang has none), and bnld's arm32 GOT, a static link of each
tested.  Probes: Apple clang 21 (armv7-linux-gnueabihf).

## bnld (self-hosted linker)

### bnld's Mach-O reader has no general section-relative (non-extern) reloc support — 🟢 ENHANCEMENT

`parse_macho` resolves only EXTERN (symbol-indexed) relocations; a non-extern
(section-number + addend) relocation in a KEPT section is rejected loud.  Today the only
section clang emits section-relative relocs into is `__compact_unwind` (unwind metadata),
which bnld DROPS (ld64 consumes it into `__unwind_info`; bnld does no unwind processing) —
so LLVM-backend + `--linker bnld` links on macOS with no section-relative resolution
needed (all data/function pointers use extern relocs).  If a future clang/LLVM object puts
a section-relative reloc in a section bnld must KEEP, add general support: map r_symbolnum
(1-based section number) → the InputSection, and resolve to (final section address +
in-section offset) — e.g. via a synthesized section-base symbol + the offset as addend, so
the existing symbol-based Relocate path works unchanged.  Until then the drop is the
correct, minimal-linker behavior.

DEFERRED 2026-09-02 (reviewed alongside the other bnld follow-ups): confirmed preemptive —
nothing currently reaches the reject (the only section-relative relocs are in the dropped
unwind sections), so this stays parked until a real clang/LLVM object needs a
section-relative reloc in a KEPT section.

## bnfmt (self-hosted formatter)

### Checking is quadratic in a package's number of declarations — 🟡 IN PROGRESS (claimed 2026-11-21, work-1; user: "can you take on the low-priority work") 🟢 LOW (found 2026-11-05, work-1, deep-nesting memoization stage)

The front end's per-declaration lists and scans are linear since binate `84fcd9281` / `3f5ed5e34`; a package's
descriptor, `.bni` export marks, init body, globals and function-value triples since `191656e51`..`2bf8681b9`; the
variables' initialization order since `57682da11`; Module.Globals and IR-gen's lookups of a package variable's
global since `438f0e242` / `6e9074441`; IR-gen's line stamping since `e82486ca6`; the hidden globals' names since
`138221910`; irbuild's pending-dtor lists since `281dff253`; LLVM codegen's return-type table since `4e8613a31`;
ir.LookupModuleFunc since `061119420`; the checker's constant, batch, interface and `.bni` lists and lookups since
`2b9f00809`, `ca2b940a7`, `f1cc83359`, `1171cc92e`, `d10469049`, `38bc19280`, `bf7609b18` and `7fa539f6d`; IR-gen's
fileHasBni since `e1cec734a`; the native backends' function-value collection since `69058c254`; the parser's
error list, statement lists and other loop-built lists since `8d414cea5`, `29706ffd5` and `ffdfb9f9d`; every
backend's package descriptor since `0f50a7857`; the name tables' hash since `b3cca6f72`; the batch's method lookup
since `d8d1b017a`; types.Type's methods since `3fcad9b54`; an interface's vtables and method sets since `275352dcb`
/ `d4d9481b7`; the module's interface registry since `244c56ecb`; irgather's type-info and satisfaction sets since
`663249af7`; the module's impl rows and type infos since `194fede92`; IR-gen's name registries since `c168d3fe4`;
generic instances since `ac9094a9c` / `3de6e7375`; a struct's fields since `fbd5789c3` / `3a42e4f75`; a function's
CFG at -O0 (dominance, loop depths, the register allocator's sort) since `531605e4f`; its dominance at -O1 (semi-NCA)
since `1a812c190`; a wide phi at -O1 since `e58e57404`; mem2reg's per-alloca walk since `295d047e7`
(claude-todo-done.md).  What is
left grows with a package's number of declarations, or a function's size, elsewhere:
- djb2 copies outside the five name tables buf.HashName now serves (binate `b3cca6f72`): lint's nameHash
  (pkg/binate/lint/namekey.bn, lint's sets and maps over identifier names; reach.bn iterates one, so a new hash
  changes its order), the lexer's kwHash (token.bn, the fixed keyword set: small, low priority) and asm's symHash
  (asm_symbols.bn, djb2 with its own mix already: a copy, not a defect).  Whether to move them is open.
- a survey of declaration shapes at 8,000 and 16,000 (binate `244c56ecb`, `--emit-llvm` / native `-c`; funcs, call
  chains, types, globals, consts and strings are linear) found these still superlinear:
  - IR-gen's ensureVariantRows (gen_iface_variants.bn) still scans m.Impls once per generic-instance reference;
    its appendVariantRows calls follow Impls order, so an index lookup per interface would reorder the variant
    rows (and the output): it needs a lookup returning a row's place (sort the matched places);
  - a probe (found reviewing binate `3de6e7375`, pre-existing): for a parameterized impl on another package's
    generic type (spec iface.crosspkg.no-orphan allows it), IR-gen's mintPrivateImplRows passes gc.PkgPath as
    that type's defining package to typeInstanceCopy, where the copy's instance is named for the type's own
    package -- a possible mis-qualification (the lookup would miss and panic); check whether a program reaches it;
  - the shapes that grow with a function's size (N loops, N locals) continue in "Compile time is superlinear in
    function size" (in the MAJOR section), which work-1 holds too;
- the checker's generic-type lookups (found 2026-12-07, temp-5, a review of the len head generic-result change;
  pre-existing): findGenericDeclKeyed (check_generic_lookup.bn) scans every stashed generic type with CharEq, and
  lookupGenericDeclScope and genericTypeDeclPkg scan as well, so N unrelated `type Ui[E any] [1]E` and N heads
  `const Kj = len(GA[[j%7+1]uint8]{})` through a chain GA -> GB -> GC -> GD take 1.6 s at 2,500 and 6.7 s at 5,000.
  The len head generic-result change (not yet landed) follows each generic of such a chain once more, about 1.5
  times the time.  Fix: key the stash by (package, name) and keep a table from a declaration to its scope and
  package;
Fix: index what these scan by name, and build the lists with vec.

### The by-name walk resolves ahead what an array length reads past where its evaluation stops: an erroneous program gets an extra cycle report -- 🔴 OPEN, unclaimed (minor: an extra diagnostic in a program rejected anyway; found 2026-12-07, work-1, review of the inferred-variable read-ahead; pre-existing, bnc from binate main `a9ae8d2c6` alike)

```
func g(x int) int { return x }
type B [g(V2)]int
var V2 [len(B{})]int
```
reports `5:14: cyclic type definition involving `B`` before `4:10: array length must be a constant integer`.
B's length is a call, so its evaluation (constval) stops there, not constant, without reading V2; but the walk that
resolves ahead what B's collection reads also reads a call's arguments (collectExprReads,
check/check_by_name_reads.bn), so it resolves V2's type inside B's collection, and V2's `len(B{})` finds B being
collected.  The same holds for a name read after an operand whose evaluation poisons the length: `[len(fv) +
len(V2)]int` with a function value fv, or `[len(t) + len(V2)]int` with a variable t that is no array or has the
error type.  Main reports it with t or fv declared with a type; once the inferred-variable read-ahead lands, a bound
variable whose type is inferred reads the same way.  Fix: needs investigation -- the reads of an array length or a
constant's value stop where its evaluation would (a call outside a `len` operand's head; after an operand that can
poison the length), or the spec says a name read only past the length's first error counts toward a cycle (check
decl.var.type-acyclic and type.named).  Test: the program above as an error test.

### A generic interface's instance at a `len` head has all its methods resolved: what its other methods read is a false cycle — 🔴 OPEN (minor: a valid program rejected; found 2026-12-07, work-1, review of the interface-method `len` head change; pre-existing)

`const K = len(gv.M(K))`, `var gv *G[int]`, `interface G[T any] { M(x int) [3]T; N() Box[T] }`, `type Box[T any]
struct { a [K]T }` is "constant definition cycle involving `K`" (checked 2026-12-07 with a bnc built from the batch
landed at binate main `b95356b0c`).  The head needs only M's one result (spec decl.var.type-acyclic,
decl.const.acyclic).  A non-generic interface's head method is found by its declaration and its result resolved alone
(binate `b25509fe7`: ifaceHeadSource, ifaceMethodSource, check/check_len_head_iface.bn), but a generic interface's
instance has all its methods resolved when it is formed, so N's result reads Box[int], whose length reads K.  Fix:
resolve the head method's result alone for an instance too; a unit test of the form, in both declaration orders.

### Does `iota` in a non-grouped local constant inside a group member's function literal take the member's iota? — 🟡 IN PROGRESS (claimed 2026-12-07, work-1; decided 2026-12-07: the member's iota, as now -- iota is usable directly anywhere in the literal, so a local constant reading it is no different; spec wording and a conformance test; and, decided 2026-12-07 after the spec review, a declaration named iota written inside such a literal hides the spec's iota, as any inner declaration hides a name (spec 9.5) -- today the compiler matches the name iota before any scope lookup, so the member's index wins (check_expr.bn checkIdent, check_const_expr.bn, constval/eval.bn, irgen gen_const_fold.bn and the by-name scans); binate.ebnf lists iota as a predeclared name, which section 3 says it is not) (found 2026-12-07, work-1, review of the bare-member function-literal iota fix; the same before it)

In `const ( A = len(func() [2]int { var r [2]int; const Z = len([1 - iota]int{}); _ = Z; return r }()); B; C )`,
the local `const Z` takes the enclosing member's iota: the program is "array length must be non-negative" at C,
whose iota is 2.  Spec decl.const.iota: iota is recognized "only inside a grouped const block; referencing it
anywhere else (including a single non-grouped `const X = iota`) is an `undefined: iota` error".  Z's declaration is
not grouped, but it is written inside a grouped block's member.  Decide: undefined (a non-grouped constant has no
iota, wherever it is written), or the enclosing member's (as now); say so in decl.const.iota, with a conformance
test either way.

### A grouped const member named `iota`, or a package-level `iota` read by a member, is a false constant cycle — 🟡 IN PROGRESS (claimed 2026-12-07, work-7/session, self-drive batch 2); was 🔴 OPEN (minor: a valid program rejected; found 2026-12-07, work-1, review of the iota-hiding change; pre-existing)

`const ( A = iota; iota; C )` is "constant definition cycle involving `A`" (A is 0, iota 1, C 2; the same group in a
function body compiles), and `const iota = A + 5` with `const ( A = iota; B )` is "constant definition cycle involving
`iota`"; a `.bni` group like the first fails alike.  Within a grouped spec's expression `iota` is the spec's index,
never a package-level declaration (spec decl.const.iota), but the by-name dependency scan adds every identifier,
`iota` among them (constDepsAt in check_const_deps.bn, through stepConstByName, bni_by_name_walk.bn and stepConstHeads
in check_by_name_results.bn).  Fix: drop `iota` from the names collected for a grouped spec (an explicit member, or a
bare member's repeated initializer); funcLitConstDeps already drops the names a literal binds itself.  Tests: both
programs as run tests, and a `.bni` variant.

### What `iota` means in a grouped const spec's declared type — 🟡 IN PROGRESS (claimed 2026-12-07, work-1, with the iota-hiding change; decided 2026-12-07: the spec's index in its type too, the package-level path to agree); was 🔴 NEEDS DECISION (found 2026-12-07, work-1, review of the iota-hiding change; pre-existing)

With `type W[T any] int8`, a package-level `const ( A W[[iota + 1]int8] = 3; B )` is `undefined: iota` (from
placeholder registration), while the same group in a function body compiles with A a `W[[1]int8]` and B a
`W[[2]int8]`; at package level with a `const iota = 3` declared, the placeholder resolves `W[[4]int8]` while the
member's check reads the index.  decl.const.iota speaks of a spec's expression; the grammar comment says a bare member
"repeats the previous spec's type+expr, iota incremented".  Decide: the spec's index in its type too (the
package-level placeholder path then follows), or `iota` unbound in the type (a spec's TypeRef resolved without it:
checkConstDeclAtIota, checkBareGroupMember, defineBniGroupMember); say so in decl.const.iota, with tests.  Related,
also unspecified: a group's first spec with no expression (`const ( A; B )`) is `iota` itself in the checker
(checkConstDeclAtIota), and section 9.1 does not say so.

### An import named `iota` wins over a grouped spec's `iota` in a selector: `iota.K` in a member compiles — 🔴 OPEN (minor: a program the rules reject is accepted; found 2026-12-07, work-1, review of the iota marker-scope change; pre-existing)

With `import iota "pkg/qq"` (qq declaring `const K = 7` and `var Arr [5]int8`), `const ( A = iota.K; B = len(iota.Arr)
)` compiles and prints 7 5.  Within a grouped spec `iota` is the spec's index, and a file's import does not hide it
(spec decl.const.iota, as the iota-hiding change words it), so `iota.K` selects on an untyped integer constant and
should be an error.  The checker resolves a selector's qualifier by plain lookups that never ask iotaIsIndex:
lookupQualifier (check_pending_uses.bn) and the many sites that call `c.Scope.Lookup(name)` and test for SYM_PKG
(check_addr.bn, check_method.bn, check_member_read.bn, check_var_resolve.bn, check_scalar_prefill.bn,
check_decl_func.bn, check_pending_impl.bn, ...), and the constant evaluator's selectors.  Fix: one helper for a
qualifier's lookup that takes `iota` as no package where iotaIsIndex holds, used at every site (grep `SYM_PKG`); a
conformance error test (a value, a type and a generic head qualified by such an import).

### A constant's declared type naming a constant declared after it is `undefined` at package level — 🟡 IN PROGRESS (claimed 2026-12-07, work-7/session ff6d76c5, self-drive batch 2); was 🔴 OPEN (minor: a valid program rejected; found 2026-12-07, work-1, review of the iota marker-scope change; pre-existing)

`const A W[[N]int8] = 3`, `type W[T any] int8`, `const N = 2` is "undefined: N" at A's type, and a group member's
declared type alike; spec decl.order.forward allows the forward reference.  registerConstPlaceholders
(check_const_resolve.bn) resolves each constant's TypeRef in declaration order while it registers the names, so a
constant declared later has no placeholder yet.  Fix: register every name first and resolve the declared types after,
or let the by-name walk resolve a constant's type dependencies, as the `.bni` walk does (bniConstTypeRef).  Tests: a
single constant and a group member, each naming a later constant in its declared type.

### Spec: decl.const.acyclic does not count a typed constant's declared type among its dependencies — 🔴 OPEN (minor: spec wording; found 2026-12-08, work-7, a review of the fix for the entry above)

`decl.const.acyclic` (docs/spec/09-declarations-and-scope.md) gives a constant's dependencies through its
initializer and its `len` operands only.  With the fix for the entry above, the checker also counts what a typed
constant's declared type's array lengths read: `var v [A]int; const A R = 3; type R = W[[M]int8]; type W[T any]
int8; const M = len(v)` is "variable type cycle involving `v`", and `func f() [A]int; const A W[[N]int8] = 2; const
N = len(f())` is "constant definition cycle involving `A`" (before the fix, "undefined: M" / "undefined: N");
check's TestConstTypeReadingItselfIsOneError pins `const A W[[A]int8] = 3` as one cycle.  Each is a real cycle --
A's type needs A's value, through M or N -- but the rule's text does not say so.  Fix: say in decl.const.acyclic
that a typed constant also depends on what its declared type needs, as a variable does on its type
(decl.var.type-acyclic), regenerate spec/rule-ids.txt, and name the rule in the test's comment.  A change to a
language rule's text: confirm the wording with the user first.

### In a type's array length, a `sizeof` or `alignof` of the type in the arguments of a `len` operand's head call is a false cycle — 🟡 IN PROGRESS (claimed 2026-12-07, work-7/session ff6d76c5, self-drive batch 2); was 🔴 OPEN (minor: a valid program rejected; found 2026-12-07, work-1, writing a test of the interface-method `len` head change; reproduced with a bnc built from binate main `a9ae8d2c6`; pre-existing)

`type T struct { a [len(f(cast(int, sizeof(T))))]int }`, with `func f(x int) [3]int`, is "cyclic type definition
involving `T`" at sizeof's operand, and so is `alignof(T)`, or an interface value's method (`iv.M(...)`) in f's
place.  The length needs only f's result (spec decl.var.type-acyclic): `len(f(len(T{}.a)))` or `len(f(cast(int,
sizeof(@T))))` there compiles, its length 3.  Likely (read, not traced): validateDimExpr (check/eval_const_int.bn),
which checks an array length's `sizeof` / `alignof` operands for opaque types, descends into a `len` operand's call's
arguments, and lays T out there while T is collected.  Fix: validateDimExpr leaves a `len` operand that has a head
to the operand's queued check (check/check_len_head.bn), which checks its `sizeof` in full.  The entry "An array
length's `sizeof` / `alignof` never applies the pointer-to-embedding rule" (claimed by work-7) changes the same
function: take this after it lands.  Test: the program above, with `sizeof` and `alignof`, as a conformance run test.

### Two more places a `sizeof` of a type in a `len` operand's head-call arguments is a false cycle: an instance a `.bni` builds, and a generic alias's target — 🔴 OPEN (minor: a valid program rejected; found 2026-12-07, work-7, review of the self-drive batch's `len` head sizeof change; pre-existing, bnc from binate main `dd1eaac17` alike)

The batch's change (the entry above) makes `[len(f(cast(int, sizeof(T))))]int` in T's own length no cycle in a `.bn`
and a `.bni`, an instance's structure in a `.bn`, and a generic's declaration.  Two places still check the operand at
once, so its `sizeof` lays out a type being resolved:
- An instance built inside a `.bni`'s build: `pkg/lw.bni` with `func F(x int) [3]int`, `type D2[T any] struct { a
  [len(F(cast(int, sizeof(W))))]int; t T }` and `type W struct { d D2[int8] }` is "cyclic type definition involving
  W" (also with `var DV D2[int8]`, `func G() D2[int8]`, or a pointer field `d *D2[int8]` naming the instance); the
  same declarations in a `.bn` compile.  Inside an instance's structure lenQueueRoot is lenRootBuild, so the operand
  is checked in full, and lenChecksQueue (check/check_len_head.bn) queues nothing under BuildingIfaceScope.
- A generic alias's target: `type A[T any] = [len(f(cast(int, sizeof(S))))]T` with `type S struct { a A[int] }` is
  "cyclic type definition involving S (in A[int], ...)"; a non-generic alias `type B = [len(f(cast(int,
  sizeof(S2))))]int` with `type S2 struct { a B }` compiles.  lenQueueRoot is lenRootNone for a generic alias's
  target, so the operand is checked at once.  (The entry "A generic alias of a struct type that takes the size of a
  type being collected is a false cycle" is a different shape: the `sizeof` is the alias target's length itself.)
Fix: check such an operand once the declarations it reads are resolved -- in a `.bni`, at the build's end
(endBniBuild); for a generic alias's target, through the batch's queue -- with unit tests of both shapes.

### In an array length already in error, a `sizeof` / `alignof` of the type in a `len` operand the evaluation does not reach is a false cycle — 🔴 OPEN 🟢 LOW (a spurious second error; found 2026-12-07, work-7, fixing the false cycle of a `sizeof` in a `len` head call's arguments; pre-existing on binate main `dd1eaac17`)

`var x int` and `type T struct { a [x + len(f(cast(int, sizeof(T))))]int }`, with `func f(x int) [3]int`, report
"array length must be a constant integer" and also "cyclic type definition involving `T`".  The length's evaluation
stops at `x`, so it never reaches the `len` operand to queue it for its full check (check/check_len_head.bn), and
the length's validation (check/eval_const_int.bn) checks the operand at once, laying T out while T is collected.  An
operand the evaluation reaches is queued and checked once T is laid out, which reports nothing more.  Fix (needs
design): queue an operand the evaluation does not reach for the batch's check too -- with no head to compare its type
with, and not checked twice when a later evaluation of a length that is not known yet reaches it.  Test: the program
above, expecting the one error (a check unit test beside the `len` head tests).

### A chain of functions whose result types each call the next, read in a generic type's array length, crashes the checker at 2,000 links when the instance is built — 🔴 OPEN 🟢 LOW (found 2026-11-28, temp-5, review of plan-placeholder-reads.md step 2's stage (b); reproduced on binate main `2a8626bea`; pre-existing)

`type Box[T any] struct { a [len(f0())]T }`, `var bx Box[int]`, `func f0() [len(f1())]int8 { ... }`, ..., `func
fN() [3]int8 { ... }` crashes bnc (SIGSEGV) at 2,000 links (the review found it compiling at 1,000).  Read from a
variable's length instead (`var V [len(f0())]int`), 20,000 links compile: the by-name walk resolves each result type
ahead of the one reading it.  It does not while an instance is built (buildingInstances), so Box[int]'s build
resolves f0's result type where its length is checked (definingFuncResult), which resolves f1's, and so on, a few
frames per link.  Fix (needs investigation): resolve such a chain without recursion inside a build too.  Test: none
yet; a deep unit test would crash the package's test binary, and a generated conformance chain (`.xfail.all`) would
do.

### A chain of variables through function-literal `len` heads crashes the checker at under 1,000 links — 🔴 OPEN 🟢 LOW (found 2026-12-07, work-1, review of the function-literal `len` head change; reproduced with a bnc built from binate main `a9ae8d2c6`; pre-existing)

`var V0 [len(func() [len(V1)]int { var r [len(V1)]int; return r }())]int`, then V1 reading V2 the same way, ...,
ending in `var VN [3]int`, compiles at 500 links and crashes bnc at 1,000 (SIGSEGV, rc 139); the same chain through
named functions (`func f0() [len(V1)]int`) compiles at 20,000, as the by-name walk resolves a named function's result
ahead (readResult).  For a function literal's head the walk stops (collectLenHeadReads,
check/check_by_name_reads.bn), so each link's head is resolved inside the one before.  Fix: the walk reads what a
called function literal's one result reads (the call's head), as it reads a named function's; a deep unit test.

### A chain of constants each naming the next only as an index key of a literal of a named array type crashes the checker — 🔴 OPEN 🟢 LOW (found 2026-12-03, temp-5, review of binate `24da9995b`; pre-existing)

With `type A [9]int`, `const K0 = len(h(func() int { a := A{K1: 1}; return a[0] }).arr)`, `const K1 = ...K2...`, ...
crashes bnc (SIGSEGV) at 1,000 links, as before binate `24da9995b`.  collectConstDeps (check_const_deps.bn) collects a
composite literal's keys only when its written type is an array (`[N]T{k: v}`), since a struct literal's keys
are field names, so each constant named only as a key of an `A{...}` literal is resolved on demand inside the
one reading it.  Fix: tell an index key from a field name by the literal's type -- a named type's declaration, through
aliases -- in the walk; collecting a field name as a dependency would make a false cycle.  Test: a generated
conformance chain beside regressions/const-chain-through-types.

### A long chain of constants read through generic functions' instances overflows the stack: `const K0 = len(G0[int8]())` with `func G0[T any]() [K1]T`, ... — 🟡 IN PROGRESS (claimed 2026-12-07, temp-5, self-drive batch); was 🔴 OPEN MAJOR (a compiler crash on a valid program; found 2026-12-07, temp-5, a review of the len head chain change's head forms; pre-existing, the same with a bnc built before that change)

With `const Z = len(G0[int8]())` and, for each i, `func Gi[T any]() [K(i+1)]T { var r [K(i+1)]T; return r }` and
`const K(i+1) = len(G(i+1)[int8]())` (the last G's length a literal 3), bnc crashes with no message at 750 levels; at
500 it compiles and prints 3.  The by-name walk reads a `len` head's needs ahead so that such chains resolve with no
recursion, but collectLenHeadReads (check_by_name_reads.bn) stops at the call of an instance whose generic's result
is an array, so each constant resolves the next by recursion.  Fix: for an instance whose generic's one result is an
array whose length reads none of the generic's type parameters (the head is that result), walk ahead what the
result's length reads -- telling a type parameter's name in the length from a package name of the same spelling --
for a generic of the batch and of a `.bni`; test with a chain of byNameLevels (check's deep tests).

Also (found 2026-12-07, temp-5, a second review of the len head chain change; the same with a bnc built before it):
a chain of constants each read through a generic type's instance whose length reads its type parameter overflows the
stack at 1,000 links -- `const Ki = len(GB[[K(i+1)]uint8]{})` with `type GB[E any] [sizeof(E)]uint8`: a composite
literal head's constant dependencies never hold the instance's type arguments, so each constant resolves the next
where the head is resolved in full.  And alternating chains through a generic function's instance (`type Ai
[len(Fi[T2]())]T2` with `func Fi[T any]() [len(A(i+1){})]T`, and with aliases for the Ai) compile in time about
n^2.3 with that change (0.79 s at 400 links, 2.35 s at 700) and overflow the stack at 800 to 1,000 links (before it
they were exponential: 2.2 s at 18 links); likely each link's signature derivation follows the rest of the chain in
place, the chains it computes there not kept (headChainsKept), not traced.  Test: both shapes at byNameLevels.

### A variable's or a type's length read through generic functions' results that each read two instances of the next takes time exponential in the chain — 🔴 OPEN (found 2026-12-07, temp-5, testing the len head chain change's review fixes; pre-existing, the same with a bnc built before that change)

`var V [len(G0[int8]())]int` or `type A [len(G0[int8]())]int`, with `func Gi[T any]() [len(G(i+1)[int8]()) +
len(G(i+1)[int16]()) - 1]T` for each i and the last generic's result `[1]T`, compiles in 2.1 s at 20 generics and
over 100 s at 30 (`const K = len(G0[int8]())` in 0.16 s at 30).  Each length's `len` head resolves the instance's
result along its chain while the instance is not defined yet (initHeadType, calleeResult, definingInstanceResult,
undefinedInstanceChain in check_len_chain.bn), which evaluates the result's length, and so both instances of the next
generic, each again: nothing keeps a generic's result resolved with its type parameters bound to themselves, as
resultKept keeps a plain function's (check_by_name_results.bn).  Fix: keep that result per generic declaration once
its resolution completes; test: the chain of 30 for a variable and for a type, as for the constant.

### A constant read through generic types whose lengths each read two instances of the next takes time exponential in the chain — 🔴 OPEN (found 2026-12-07, temp-5, a review of the len head generic-result change; pre-existing, the same with a bnc built before the len head chain change)

`const K = len(GB0[int8]{})` with, for each i, `type GBi[E any] [sizeof(E) + len(GB(i+1)[int8]{}) +
len(GB(i+1)[int16]{})]uint8` and the last generic `[sizeof(E)]uint8` compiles in 0.5 s of user time at 14 generics,
1.5 s at 16 and 5.1 s at 18 (a bnc built before the len head chain change; the review's runs with one built from it
agree).  Each length takes its type parameter's layout, so each head's instance is resolved in full; a generic's
instances are cached by their type arguments, so the time likely goes to work done per head and not kept -- not
traced.  The generic functions' form is the entry above.  Fix: trace where the time goes (`sample` at 20 generics);
test: the chain at 30 in check's tests.

### A chain of types or variables whose lengths read a generic type's instance before the next link overflows the stack: `type Ai [len(GB[int8]{}) + len(A(i+1){})]uint8` — 🔴 OPEN (minor: a crash on a deep program; found 2026-12-07, temp-5, a review of the len head generic-result change; pre-existing, the same with a bnc built before the len head chain change)

With `type GB[E any] [sizeof(E)]uint8` and, for each i, `type Ai [len(GB[int8]{}) + len(A(i+1){})]uint8`, bnc
crashes with no message (SIGSEGV) at 6,000 links; with the operands the other way round (`len(A(i+1){}) +
len(GB[int8]{})`) it compiles.  The same holds for variables (`var Vi [len(GB[int8]{}) + len(V(i+1))]uint8`),
aliases, a generic the head chain follows (`type GA[E any] [3]E`) and `sizeof(GB[int8])`; a chain of constants
(`const Ki = len(GB[int8]{}) + K(i+1)`) compiles.  Likely cause (not traced): the by-name walks drop a declaration's
reads after the first stop (`if next == byNameReadStop { k.i = k.reads.count() }`, check_by_name_walk.bn and the
alias, variable and batch walks), and the instance's reads end with one, so the next link is not read ahead and is
resolved by recursion.  Fix: needs investigation; test: the type and variable chains at byNameLevels (check's deep
tests).

Also (found 2026-12-07, temp-5, a second review of the len head generic-result change; the same with a bnc built
before the len head chain change): a generic function's instance called before the next link overflows the same way
-- `func H[T any]() [1]T` with `var Vi [len(H[int8]()) + len(V(i+1))]int`, at 6,000 links -- and so does such a call
inside a generic function's result length that the walk reads ahead: collectLenHeadReads appends a stop after the
head of a generic function's instance.

### A chain of generic functions declared first to last, each one's result length calling the next, overflows the stack at 1,000 links with no head reading it — 🔴 OPEN (minor: a crash on a deep program; found 2026-12-07, temp-5, a review of the len head generic-result change; pre-existing, the same with a bnc built before it)

`func G0[T any]() [len(G1[int8]())]T { ... }`, `func G1[T any]() [len(G2[int8]())]T`, ..., `func G1000[T any]()
[1]T`, and no constant, variable or type reading G0: bnc exits 139 (SIGSEGV) at 1,000 links, at 500 when each length
also adds 20 constants; 250 compile, and the same chain declared last to first compiles at 3,000.  Each function's
signature is derived in its batch turn (stepBatchFunc -> collectFuncDecl -> resolveFuncDeclType), and evaluating its
result length checks the call `G1[int8]()`, which derives G1's signature in place (evalArrayLen -> constval Eval ->
checkerEnv.Len -> lenOperandType -> checkDimOperand -> checkCallExpr), and so on down the chain: a level per link,
as the heads' chains nested before the by-name walk read them ahead.

Fix: read ahead what a generic function's signature needs before deriving it -- the instance calls in its result
lengths -- as the by-name walk reads a head's chain ahead, so a forward chain's signatures are derived last link
first, with no nesting.  Related: "A long chain of constants read through generic functions' instances overflows the
stack" (the heads' side).

### A function named in its own result type by a `len` head is "undefined", not a cycle: `func F() [len(F())]int` — 🔴 OPEN (minor: a wrong diagnostic for an invalid program; found 2026-12-07, temp-5, a review of the len head chain change's head forms; pre-existing, the same with a bnc built before that change)

`func F() [len(F())]int { var r [1]int; return r }` is "undefined: F", and the generic `func G[T any]()
[len(G[int]())]T { var r [1]T; return r }` is "undefined: G" and "int is a type, not a value" (`G[int]` read as an
index of the undefined G).  Each is invalid -- the head of `len(F())` is F's result, whose length is that `len`
(spec decl.var.type-acyclic) -- but the diagnostic should name the cycle once, as `func F() [K]int` with `const K =
len(F())` does ("constant definition cycle involving `K`").  F is not bound while its own signature is resolved.
The `.bni` counterpart is the first bullet of "A `.bni` constant reading a variable whose type names the constant
is reported otherwise than in a `.bn`".  Fix: report a function whose signature's length reads its own call as a
cycle involving it; a unit test for the plain and the generic form.

So is a method named in its own result type through a variable: `func (r R) M() [len(V.M())]int8` with `var V R` is
"undefined: M", in a `.bn` and in a `.bni` alike (found 2026-12-07, temp-5, a review of the `.bni` method-head walk;
the same on main).

Back-burnered 2026-12-07 (work-6, self-drive batch): the functions a fix changes (definingFuncResult,
definingInstanceResult and instanceMethodResult in check_var_head.bn, the callers of enterResultAlone) are being
reworked by temp-5's in-progress len head chain work, which also adds a `.bni` path (bniChainResult) that gives
such a call no head the same way; fix it once that lands, on both paths.  The approach drafted: where
enterResultAlone reports the result already being resolved, report "result type cycle involving `F`" at the
declaration (addKeptError, counting a standing error) and give the head the error type, so its `len` reports
nothing more; a call of F in the body of a function literal passed at the head stays valid.  The spec has no rule
for it: decl.const.acyclic and decl.var.type-acyclic cover constants and variables; a new func.result.acyclic in
§10.1, after func.sig.identity, would say a function's or method's result type may not depend on itself.

### A `.bni` method of a generic type's instance called at a `len` head is resolved in full: a false "invalid recursive type alias" — 🔴 OPEN (minor: a valid program rejected; found 2026-12-07, temp-5, a review of the len head chain change; pre-existing, the same with a bnc built before it)

In a `.bni`, `type T2 = [K]uint8`, `type Box[X any] struct { x X }`, `func (b Box[X]) M() [3]T2`, `var RV Box[int]`
and `const K = 16 + len(RV.M())` is "invalid recursive type alias T2 (in Box[int], instantiated at ...)"; the `.bn`
twin gives K = 19 (spec decl.var.type-acyclic: the head is M's one result, `[3]T2`, whose length needs no T2).  The
batch resolves such a method's result along its chain alone for the instance (instanceMethodResult,
check_var_head.bn); a `.bni` has no counterpart, so Box[int]'s M is resolved with the instance's whole build.  Fix:
the `.bni` counterpart; a unit test against the `.bn` twin.

### A `len` head whose chain reaches a struct reports a cycle through the struct's fields, not "len argument must be slice or array" — 🔴 OPEN (minor: a wrong diagnostic for an invalid program; found 2026-12-07, temp-5, a review of the self-drive batch; on main: bnc-0.0.17 reports the right one)

`const K = len(f())` with `func f() A`, `type A N` and `type N struct { x [K]int }` is "cyclic type definition
involving `N`" on main (a compiler built from main before temp-5's self-drive batch) and with that batch; bnc-0.0.17
reports "len argument must be slice or array" and that K's initializer is not a constant expression.  The same with
a function literal called at the head (`len(func() A { ... }())`), and through an interface value's method
(ifaceHeadResult), which adds "constant definition cycle involving `K`".  The head's type is resolved in full where
its chain reaches no array -- lenChainType (check_len_chain.bn) resolves the first named type it followed in full
when the chain reaches a type expression that is no array (lenChainNeverArray) -- and A's fields read K.

Fix: give such a head a type that is no array without resolving the named type's fields, so that `len` reports its
own error -- while keeping lenChainMatches (drainLenChecks' check that an operand's full type is its head's along
the chain) satisfied, which a stand-in type would not be as it stands: a design point.

Also (pre-existing, bnc-0.0.17 the same): when a function literal's chain length is itself an error, its whole
signature is resolved (funcLitResult), which can add "invalid recursive type alias T" for a cycle running T -> K ->
T: `type T = [K]int` with `const K = len(func() [Undef]T { ... }())` reports it beside "undefined: Undef".

### A `.bni` generic whose parameter's type reads the constant, called at a `len` head, is "undefined" — 🔴 OPEN (minor: a valid program rejected with a wrong diagnostic; found 2026-12-07, temp-5, a review of the len head chain change; pre-existing, the same with a bnc built before it)

In a `.bni`, `var Z [3]int`, `func G[T any](x [K]int) T` and `const K = len(G[[3]int8](Z))` (G declared before K or
after it) is "undefined: G" and "type not valid in expression position"; the `.bn` twin gives 3 (the head is G's one
result, the type argument `[3]int8`; the parameter's `[K]int` is not needed).  A `.bni` generic named at a head is
defined in full on demand (genericFuncNamed, lookupDeclOnDemand), its signature with it, which reads K while K is
being resolved; a batch's has the instance's result resolved alone (definingInstanceResult).  Fix: the `.bni`
counterpart; a unit test against the `.bn` twin.

### Does a generic function's instance called at a `len` head need the type arguments its result does not read? — 🔴 NEEDS DECISION (found 2026-12-07, temp-5, a review of the len head chain change)

`func P2[U any, T any]() T { var r T; return r }` with `const K = len(P2[[K]int8, [3]int8]())` is "constant
definition cycle involving `K`", before the len head chain change and after.  Spec decl.var.type-acyclic gives "a
call ... of a generic function's instance" the head "the function's one result", here `[3]int8`, but does not say
whether the instance's other type arguments (`[K]int8`) are needed.  Options: (a) not needed -- a type argument the
result does not read is like a parameter, which a head does not need (a declared function's, and a function
literal's: "A function literal called at a `len` operand's head has its whole signature resolved"); the head's
walk and the constant's dependencies would read only the type arguments the result reads, and K is 3; (b) needed
-- an instance is its whole type-argument list; the spec would say so ("of a generic function's instance, its type
arguments"), and the checker is unchanged.  Recommended: (a), as for parameters.

Facts (2026-12-07, temp-5, probed with bncs built before the len head chain change and with it): a type argument
spelled through an alias is not needed today -- with `type T2 = [K]uint8`, `const K = 16 + len(G[T2]())` is 19 for
`func G[T any]() [3]int` and for `func G[T any]() [3]T` -- while the same argument spelled in place is a cycle
(`len(G[[K]uint8]())`, `len(Id[GA[[K]uint8]]())`), whether the result reads it as its element or not at all: the
constant's dependencies hold the constants an instance's type arguments name in place (lenHeadConstDeps).  So (b)
would make the alias forms cycles too, and (a) the in-place forms 19.  A generic type's instance at the head
(`len(GA[[K]uint8]{})` with `type GA[E any] [3]E`) is 19 with the len head chain change, spelled either way, as a
named type's underlying type (decl.var.type-acyclic).  A variable already takes (a), before the change and with it:
`var V = [len(G[[len(V)]int8]())]int{}` is a `[3]int` for both Gs, as is `var V [len(Id[[3][len(V)]int8]())]int`.

### A generic type declared as its type parameter, at a `len` head, is resolved in full: a false cycle — 🔴 OPEN (minor: a valid program rejected; found 2026-12-07, temp-5, a second review of the len head chain change; the same with a bnc built before it)

With `type GI[E any] E`, `const K = len(GI[[3][K]int8]{})` is "constant definition cycle involving `K`"; the length
is 3 (decl.var.type-acyclic: through a named type's underlying type, only the array the length is read from).
lenChainGeneric (check_len_chain_named.bn) gives up when the generic's chain reaches one of its type parameters, so
the instance is resolved in full.  Fix: at a type parameter, go on along the matching type argument's chain, in the
instance's scope; test in a `.bn` and a `.bni`.  (The call form, `len(G[[3][K]int8]())` with `func G[T any]()
GI[T]`, rests on the decision above.)

### A `len` head's instance of a generic type whose length takes one type parameter's layout needs its other type arguments: a false cycle — 🔴 OPEN (minor: a valid program rejected; found 2026-12-07, temp-5, a review of the len head generic-result change; pre-existing, the same with a bnc built before the len head chain change)

`type GA[E any, F any] [sizeof(F)]E` with `const K = 16 + len(GA[[K]uint8, int32]{})` is "constant definition cycle
involving `K`"; spec decl.var.type-acyclic makes K 20: `len(e)` needs only the array its length is read from, not
the types that array holds, and its length takes only F's layout.  The same with a blank first type parameter (`type
GB[_ any, E any] [sizeof(E)]uint8`, `len(GB[[K]uint8, int32]{})`).  The head chain follows a generic only when its
length's value depends on none of its type parameters (lenChainGeneric, ArrayLenDependent); otherwise the instance
is resolved in full, every type argument with it, and the by-name walk reads every type argument ahead.  Fix: for a
length that takes some type parameters' layouts, have the head need only those type arguments (resolve the chain
with only those parameters bound, or the element left unresolved), and read ahead only those; test: the two programs
above in check's tests (K = 20).

### A `.bni` constant indexing a literal of a named type that reads it reports "cannot index this type", not the cycle — 🟡 IN PROGRESS (claimed 2026-12-07, temp-5, self-drive batch); was 🔴 OPEN (minor: a wrong diagnostic for an invalid program; found 2026-12-07, temp-5, a second review of the len head chain change; the same with a bnc built before it)

In a `.bni`, `type A [3][K]int` with `const K = len(A{}[0])` reports only "cannot index this type"; the `.bn` form
reports "cyclic type definition involving `A`".  Not traced: likely the index sees A's placeholder, its underlying
type not set while K is resolved.  Fix: report the cycle as the `.bn` does; test: the `.bni` program as an error test.
The len head chain change reaches it in one more form, which reported the cycle before: `type C A`, `type A [3][K]int`,
`const K = len(C{}) + len(C{}[0])` in a `.bni` (the head of `len(C{})` no longer resolves A in full).  Cause:
typeBeingBuilt (check_layout_not_built.bn), which the index check asks (valueTypeNotBuilt), knows a batch's types
being collected and instances being built, not a `.bni`'s types being resolved (BniBuild.TypesResolving).

### A named type over the error type still cascades: a conversion, an untyped constant assigned to it, arithmetic, a method call — 🟡 IN PROGRESS (claimed 2026-12-07, work-6, self-drive batch); was 🔴 OPEN (minor: extra diagnostics for an invalid program; found 2026-12-07, work-7, review of the cyclic-type change; pre-existing)

`type E Nope` reports "undefined: Nope", and then, in `func f(a E, b E)`, `var e E = 5` is "cannot assign
untyped int to E", `cast(E, 1)` and `cast(int, a)` "cast does not support this conversion", `a + b`
"arithmetic op requires numeric operands", and a method call on such a value "cannot access field on this
type".  A cyclic type (`type CA CA`), whose underlying type is the error type once its cycle is reported, does
the same.  E's mistake is reported already; these checks test the underlying type's kind, and isErrType is false
for the named type.  Fix: treat a named type whose underlying type is (through named types) the error type as
the error type in those checks -- an isErrType that peels named types, or the resolver giving a use of such a
name the error type -- with a unit test of each form.

### A value of a type declared over a mistake still cascades as an index, a slice bound or `unsafe_index`'s operand — 🔴 OPEN (minor: extra diagnostics for an invalid program; found 2026-12-07, work-6, review of the batch's "a value of a type declared over a mistake reports nothing more" change)

With `type E Nope` and `a E`, `arr[a]`, `s[a:2]` and `unsafe_index(s, a)` report "undefined: Nope" and then that the
index must be an integer: check/check_expr_index.bn's index-operand guards (`!idxType.IsInteger() &&
!isErrType(idxType)`, and the slice bounds' `lt` / `ht`) test the error type's kind alone.  The change named above adds
overErrType (check_cascade.bn: the error type through named types, aliases and `readonly`) and asks it at every other
use of such a value; it left this file to the claimed entry "An alias of the error type is not taken as the error
type", which changes the collection's side of the index and slice checks (`a[0]`, `a[1:2]`).  Fix, once both have
landed: overErrType at the index-operand guards and at `unsafe_index`'s collection guard (`isErrType(collType)`),
with cases in check_cascade_test.bn's TestCheckTypeOverMistakeOneError.

### A type parameter whose constraint is a mistake cascades: a method call on its value is "undefined" — 🔴 NEEDS DECISION (back-burnered 2026-12-07 by work-6's self-drive batch; its fix is not landed); was 🔴 OPEN (minor: extra diagnostics for an invalid program; found 2026-12-07, work-6, review of the batch's "a value of a type declared over a mistake reports nothing more" change; pre-existing)

`func G[T Nope](x T) { x.M(); var f = x.M; _ = f }` reports "undefined: Nope" at the constraint and then "undefined: M"
at each selection: the constraint resolves to the error type, and the member lookup through the type parameter's
constraint finds no M.  Fix: a type parameter whose constraint is the error type (or a type over it, overErrType) has
every member -- a selection on its value is the error type, reporting nothing more -- with a unit test of a call and a
method value.

A fix (not landed) resolved such a constraint to the error type (resolveTypeParamConstraint), made a selection on the
parameter's value the error type (checkSelectorExpr), let the parameter satisfy any constraint
(typeSatisfiesConstraintIn), skipped its instances' bodies as a generic's whose body check failed (BodyErrs), and kept
the errors of `x.f = 1`, `&x.f` and `x.f++`.  Its second review found:
- Letting the parameter satisfy any constraint moves "does not satisfy" out of the declaration into every instance
  where the generic instantiates another with it -- a signature (`func G[T Nope](h *Holder[T])` with `type Holder[U
  Getter] struct { u U }`), a struct field, a generic interface's method, an alias target, an impl: `G[int]` reports
  "type argument int does not satisfy constraint Getter (in G[int], ...)" once per instance, where bnc-0.0.17
  reports one error at the declaration.
- Skipping the instances' bodies hides an error only an instance shows (`var b [sizeof(U)]uint8 = a` beside a second,
  valid parameter U), as BodyErrs does for a generic whose body has an error; the program is still rejected.
- A constraint that mentions the error type without being it (`[T Eq[Nope]]`) is not judged (constraintJudged), but
  its instances' bodies are checked: `x.Same(x)` gives "cannot access field on this type (in G[int], ...)".
- A selection typed the error type hides uses no constraint makes valid: `var n int = x.M`, `x.M[0]`, `x.M + 1`, `if
  x.M {}`, `x.M() = 1` (a selection on a type parameter's value is a method value or nothing).
- The selection guard looks through named types (selectorFieldBase), but a constraint's methods are reached through T
  or an unnamed pointer to it alone: `p.M()` with `p PT[T]` (`type PT[U any] *U`) reports nothing more.
- `x._ = 1` reports "`_` cannot be selected" and then "cannot assign to a non-addressable value".
Decision needed -- what an instance of a generic over a mistaken constraint reports: (a) nothing of its own (body,
signature, structure, impls: the BodyErrs policy, extended), hiding errors only an instance shows while the mistake
stands -- recommended: one mistake, one error; (b) only what does not come from a mistaken parameter's argument, which
needs each instantiation traced to the parameters it is formed from; (c) the parameter not taken as satisfying any
constraint, so its "does not satisfy" errors stay at the declaration (one per use there), and only selections and
instance bodies are quiet.

### A type argument that does not satisfy its constraint cascades into the instance's body: "cannot access field on this type (in G[int], ...)" — 🔴 OPEN (minor: extra diagnostics for an invalid program; found 2026-12-07, work-6, review of the type-parameter-over-a-mistaken-constraint change; pre-existing)

`interface Getter { Get() int }`, `func G[U Getter](u U) int { return u.Get() }` and `_ = G[int](1)` report "type
argument int does not satisfy constraint Getter" at the call, then "cannot access field on this type (in G[int],
instantiated at ...)" at `u.Get()`: the instance's body is checked (checkFuncInstance, check_instance_body.bn) with U
as int, which lacks the Get the constraint promised.  An instance whose type argument missed its constraint stands for
that mistake.  Fix: such an instance has its signature alone judged again (rejudgeInstanceSignature), as an instance
of a generic whose body check failed does -- a generic type's method instances too -- with a unit test of a function
and of a generic type's method.

### An alias of the error type is not taken as the error type: "cannot index this type" after the alias's own error — 🟡 IN PROGRESS (claimed 2026-12-07, temp-5, self-drive batch, with the `.bni` index-cycle diagnostic below: the index and slice checks report nothing of a type whose wrappers stripped are the error type, as `len` does); was 🔴 OPEN (minor: an extra diagnostic in a program rejected; found 2026-12-07, temp-5, a review of the len head chain change; pre-existing for an alias of an undefined type)

`type A = [3]Undef`, `var V A` and `V[0] = 1` report "undefined: Undef" and then "cannot index this type" at the
index.  An array of an undefined element resolves to the error type, so A is an alias of the error type; isErrType
(check_cascade.bn) sees only the error type itself, so the index check (checkIndexExpr) goes on, StripWrappers reaches
the error type, and it is no array.  With the len head chain change a recursive alias (`type A = [3]A`) resolves to
the error type too (it was void), and gets the same extra error.  Fix: an alias whose target is the error type is the
error type -- bound to it (collectTypeDecl), or seen through by isErrType; a unit test with both programs.

The same in a constraint and in assignments (found 2026-12-07, work-6, reviews' probes): with `type A = Nope`, `func
G[T A]` adds "constraint must be `any` or an interface name" after "undefined: Nope", and with `type Q int` and `a A`,
`var q Q = a`, `var n int = a` and `var b A = n` each add "cannot assign" -- A could be Q or int itself (the batch's
undecidedBeside, check_cascade.bn, decides it as it does a named type over a mistake).

### A `len` nested in a headless operand reads its variable's named array type's length, while naming the variable reads none: the spec does not tell the two apart — 🔴 NEEDS DECISION (found 2026-12-03, temp-5, review of docs `6ba9919`; binate main `6580e372e`)

With `type T [K]int` and `var V T`, `const K = len(h(func() int { return len(V) }).arr)` is "cyclic type definition
involving `T`", while `var b = V; return 0` in the same body gives 3; with a local, `var a T; return len(a)` is the T
cycle and `var a T; return 0` gives 3.  decl.const.acyclic and decl.var.type-acyclic say a headless operand needs
"the type of each variable ... it names": read as the type's declaration only (as a signature needs only a named
type's declaration, the user's decision of 2026-11-01), both are valid; read as its definition, both are cycles.  The
checker checks the operand at once, so the inner `len(V)` reads T's array, as a `len` does.  Options: (a) the spec
says the needs of each `len` inside a headless operand are the operand's too (the checker's behaviour; no code
change); (b) such an inner `len` needs nothing for the outer value, and the checker reads only what the outer
`len` needs (a change: the body's own `len`s would be checked later, as a head's arguments are).  Recommended: (a).

### A large expression is checked in time quadratic in its size — 🟡 IN PROGRESS (claimed 2026-12-07, work-7/session ff6d76c5, self-drive batch 2); was 🔴 OPEN 🟢 LOW (compile time; found 2026-11-23, work-1, review of the init-order walk; pre-existing)

A composite literal of n integer constants checks in 0.52 s at n = 20,000 and 2.04 s at 40,000, in a function body
as well as in an initializer; where is not pinned down yet.  In a package variable's initializer the initialization
order adds more: collectVarDepsIn (check/check_var_resolve.bn, and check_var_resolve_iife.bn's walks of a literal's
body) returns an initializer's reads as a slice copied on each append, so `var a [40000]int = [40000]int{w0, ...}`
with 40,000 variables wi took 4.97 s against 2.59 s for the same literal in a function (`sample`: 620 of 803 check
samples in collectVarDepsIn).  Fix: find the literal's quadratic step (a profile of the 40,000 case); collect the
reads into a vec (the deps threaded through ~35 collectVarDepsIn sites, and check_var_free_reads.bn's caller).

### An alias's walk frame resolves none of its constants ahead: its calls carry no constant list — 🔴 OPEN 🟢 LOW (found 2026-11-25 by the review of the batch's constant index; pre-existing)

check/check_pending_alias.bn pushes an alias's by-name call with empty constant lists (`byNamePush(byNameAlias, ...,
noNames, noDecls)`), and the calls it makes inherit them (byNameCallFrom), so startConstByName's findConstDecl finds
none of the constants an alias's target reads, and resolving them ahead does nothing: each is resolved on demand where
it is read (batchConstOnDemand).  No wrong output seen; a 20,000-link chain alternating aliases and constants (`type
Ai = [Ci]int8` / `const Ci = sizeof(Ai+1)`) compiles in 2.2 s.  Fix: pass the batch's lists (b.ConstNames /
b.ConstDecls) as the other batch walks do, or say why the alias walk must not resolve constants ahead.

### clang crashes compiling the -g debug info of a 20,000-struct ring — 🟡 IN PROGRESS (claimed 2026-11-21, work-1; user: "can you take on the low-priority work") 🟢 LOW (found 2026-11-15, work-1, deep-nesting codegen stage)

With -g, bnc emits the debug info of a ring of structs each holding a pointer to the next (binate `7f47f5003` interns
it from a stack), but clang (Apple clang 21, arm64) crashes compiling it ("Illegal instruction: 4") at 20,000 structs;
2,000 compile in 0.1 s.  Each struct's DICompositeType has a member whose DIDerivedType points at the next struct, so
LLVM follows the ring through its own type graph, presumably recursively.  The native back ends emit no DWARF.
Options: describe a struct reached through a pointer by a declaration (DIFlagFwdDecl with an identifier) so the
graph has no long path, or accept it as LLVM's limit.

### A chain of aliases over containers of the next (`type S0 = @[]S1`) is checked in time quadratic in its length — 🟡 IN PROGRESS (claimed 2026-11-23, work-1; user: "Yes, add it to the list") 🟢 LOW (compile time; found 2026-11-23, work-1, review of the unsafe_cast retype change; pre-existing)

checkDeclsEmbedding's requireSizedType walks each alias declaration's whole type, and an alias over a container of
the next alias is a type as deep as the rest of the chain, so the opaque rules (rulesSigsStep,
partsPointToOpaqueEmbedding / pointsStep) and requireFittingParts take time linear in that depth for each
declaration.  The kept sized aliases (check_sized_kept.bn, binate `18aa10c40`) stop only at an alias reached
through alias and readonly links from the top, not at one inside a container.  Valid chains reach 1,024 levels
(type.named.depth): 250 links 0.09 s, 500 0.22 s, 1,000 0.79 s (user CPU, current main's checker); past the cap
each declaration is reported too deep after the same walks (4,000 links 13 s).  Fix: let these walks stop at a
kept alias anywhere in a type, which needs the kept answers per view and frame the opaque walks take (pointsStep,
rulesSigsStep).

### An impl's vtable has ~2^h slots on a ladder of diamonds: each ancestor's full vtable is laid out inside it — 🔴 NEEDS DECISION 🟢 LOW (compile time and code size; found 2026-11-23, work-1, measuring the interface-ancestor walks)

An impl's vtable is `[any-block][P1 full vtable][P2 full vtable][own]` (ifaceFullMethods, irdata.BuildImplVtable,
codegen emitImplVtables), each parent's full vtable laid out whole inside it, so that an upcast to an ancestor is a
constant offset into the source's vtable (iriface.IfaceParentSlotOffset, codegen emit_iface_upcast.bn, the VM
alike).  An ancestor reached by two paths is laid out once per path: on a ladder of diamonds (`I_k : A_k, B_k`, A_k
and B_k over I_k+1) an impl of I0 has ~2^h slots.  `impl *T : I0` at height 10 is 6 MB of LLVM IR; height 12 takes
67 s to compile, nearly all in emitImplVtables; height 14 runs past 300 s.  (The checker's own walks of such a ladder
are exponential too -- "The walks over an interface's ancestors ..." below.)  The layout is implementation-defined
(spec Annex B is informative), but compiled code and the VM share it.  Decision needed: keep it (a ladder of
diamonds is rare in practice), or lay a shared ancestor out once, which changes the upcast from an offset into the
source's vtable to something else (an ancestor's vtable of its own per impl, found at the upcast; or per-view
offset tables).

### A method call in a `len` operand on a receiver the check rejects also reports a constant cycle, and a `**T` receiver in a variable's length reads "cannot access field on this type" — 🔴 OPEN (minor: misleading diagnostics; found 2026-11-28, temp-5, review of plan-placeholder-reads.md step 2's stage (b); reproduced on binate main `2a8626bea`; pre-existing)

With `type T struct { z int }` and `func (t T) m(x int) [3]int`:
- `const K = len(u.m(K))` with u undefined reports "undefined: u" and "constant definition cycle involving `K`";
  with `var pp **T`, `const K = len(pp.m(K))` reports "m: a method's receiver is looked through one pointer level
  only; dereference it first" and the same cycle.  The call has no head, so the constant walk takes its argument K
  as K's dependency, and the cycle it reports follows from the receiver's error.
- With `func (t T) m(y [len(W)]int) [3]int` and `var pp **T`, `var W [len(pp.m([3]int{}))]int` reports "cannot
  access field on this type" at `pp.m`, where the constant's form says the receiver is looked through one pointer
  level only.
- With `var iv *I` and `interface I { M(o Self, x int) [3]int }`, `const K = len(iv.M(nil, K))` reports the error
  for a method whose signature names Self called through a value, and "constant definition cycle involving `K`";
  the variable form (`var V [len(iv.M(nil, len(V)))]int`) reports only the first (found 2026-12-07, work-1, review
  of the interface-method `len` head change).
Fix (to design): no cycle report from a dependency the value's own error already accounts for, and the
pointer-level message for a method selected through `**T` wherever it is read.  Test: none yet.

### bnfmt's time grows exponentially with the nesting depth of commented function literals and types, and of literals in blocks on one line — 🟡 IN PROGRESS (claimed 2026-12-02, temp-4; user: "go ahead and take on the 30 LOW bnfmt entries") 🟢 LOW (found 2026-10-19, temp-4, review of the rendering cache; calls and composites fixed in binate `922992893`, blocks, struct types and uncommented literals in binate `9090deeff`, commented function types in binate `65e34ee53`)

Still exponential after binate `9090deeff` (timed with a bnfmt built from it):
- Function literals nested in each other's bodies with a comment in each body: about 3x per level (8 deep
  0.03 s, 12 deep 2.9 s, 16 deep past 60 s).  With `x := func() int {` … `}() /* s */ + 1 // t` in each
  body, 8 deep takes 12 s.
  A statement with a comment no list prints on its last line is printed twice to reserve the comments after it
  (printTrailing, print_trail.bn; see the inner-comment entry), which doubles this per level.
  Where the time goes (2026-12-06): per level, `return func() int {` … `}()` prints the inner literal three
  times -- in the measure of the call at column 0 (exprListSingleLine), rendered alone there first so that the
  lists in it claim their comments before the head's gap does (claimAfterExpr) and again inside the call, then
  in place -- and each print of a body takes its comments through a fresh cursor (innerCursor), so nothing
  rendered in it is read again.  Without the comments the nest is polynomial (print_deep_cost_test.bn).
  Keeping one cursor per body and struct type across its prints, with the claims made through it (a WIP
  commit, not landed), made 32 deep 0.01 s but changed 4,025 of 38,661 outputs and lost comments: a marked
  line's one-line trial claims a body's `/* c */` through one printer, and the expanded print then skips it as
  claimed.  A fix that holds: each print of a body starts with no claims, under a cursor id kept across its
  prints, and a rendering read again -- from the render cache, the type renderings (print_typememo.bn) or the
  overrides (setOverride) -- makes again the claims it made, as a reading back's shared renderings do
  (replayClaims); that would also cover what the claims epoch does.
- A function literal passed as an argument in blocks nested on one line (`if x { k(func() { … }) }` in each
  literal's body): about d^6 since binate `f948703ee` kept a literal's body short in a block's one-line trial
  (0.12 s 16 deep, 14 s 32 deep; about 3x per level before).  Where the rest goes is not looked at yet.
- Struct types nested on one line with no comments (`type S struct { f struct { f … int } }`): about 3x per level
  past 12 deep (12 deep 0.04 s, 14 deep 0.44 s, 16 deep 3.2 s, 20 deep past 60 s; main and the pinned bnfmt the
  same).  Written over lines they take no time (bnfmt's own output, a level a line, 16 deep: 0.00 s; 1,024 levels
  written eight a line: 0.02 s).  Found 2026-12-07 timing conformance/spec/07-types/305_type_depth_nested_syntax.bn.
The cap past 12 nested lists (binate `5262e31c9`) does not bound these: an element holding a function literal
keeps the read-back check, as a block's layout follows its source.  Real code does not nest this deep.

### bnfmt takes 12 s on a function type nested 1,024 deep, where a struct type as deep takes 0.01 s — 🔴 OPEN 🟢 LOW (found 2026-12-07, temp-4, timing a corpus comparison's timeout; main the same)

`type F *func(*func(` … `int)` … `) int` with 1,024 levels, the F of
conformance/spec/07-types/305_type_depth_nested_syntax.bn (the file takes 13.5 s to format): the time grows about
4.5x per doubling of the depth (128 deep 0.11 s, 256 deep 0.48 s, 512 deep 2.3 s, 1,024 deep 12 s; the pinned bnfmt
52 s).  The output grows 4x per doubling, each level's line indented a tab more (1 MB at 1,024 deep), but the file's
struct type S, as deep and with as much output, takes 0.01 s.  Hygiene does not format conformance/, so only
sweeps over the tree pay it.

Cause (found 2026-12-07, counting calls in a scratch build): a function type's parameter is a list item whose text is
rendered at column 0 (typeItem, kept by itemNodeAt) for whether it spans lines, its first line and its one-line width;
a rendering that spans lines prints a nested item in place (printItem), not from a kept rendering, so each level's
text prints the whole nest below it again, at indents of its own.  At 512 deep printFuncType runs 351,707 times (about
2.7 d²/2) and 87 million tabs are written (about ⅔ d³) for 257 KB of output.  A struct type's fields are not list
items, so its layout follows its source with no such text.  Only the first line of an item text that spans lines is
read (hasNewline, firstLineLen, lineShare), and the one-line width (listItem.flat) only against the cap, so a fix
would measure such an item without rendering it whole: a change to every list's item measure, for nests no real code
reaches.  Unclaimed for that reason (temp-4 self-drive batch).

### bnfmt's time grows with chains nested in call arguments (`gg(a * (b + …), c)`) — 🔴 OPEN 🟢 LOW (found 2026-12-04, temp-4, review of binate `226231728`, which made the nests without the call polynomial; pre-existing)

`x = gg(aaaa * (bbbb + gg(aaaa * (bbbb + …), cccc)), cccc)`, chains in parentheses nested in call arguments, take
0.89 s 14 deep, 1.7 s 18, 2.3 s 22 and 3.5 s 26 with a bnfmt built from binate `226231728` (main before it: 11.1 s
26 deep; a review's timing): growing about as d^2.2, near the output's own quadratic growth, but some 50 times
slower than the same nest without the calls (0.06 s 30 deep, 2.3 s 120).  Real code does not nest this deep.
Where the time goes (a profile, 2026-12-08, temp-4, which unclaimed the entry): each call level renders its
arguments at the call's column, and each chain inside renders its operands again at other columns, so the
render cache, keyed by column, misses, and each level renders its subtree again: about d^2 times the nest's
size.  A fix reworks how renderings are keyed (what a rendering at one column can tell about another).

### bnfmt moves a line comment after a trailing block comment that spans lines to the next declaration — 🟡 IN PROGRESS (claimed 2026-12-08, temp-4, self-drive batch; user: "yes, and take care of them in self-drive mode") 🟢 LOW (found 2026-12-08, temp-4, a review of the leading comment-run change; main the same)

`var x int = 1 /* a` / `   a2 */ // c` / `var y int = 2` prints `var x int = 1 /* a` / `   a2 */`, a blank line,
`// c` / `var y int = 2`: the line comment that ended x's line goes on to y's, where it reads as y's doc comment,
after a blank line the source does not have.  In a statement (`x := 1 /* a` … `a2 */ // c` in a block) it goes to a
line of its own with no blank line.  Formatting the output again keeps it.  Cause not looked at yet.  The comment
should stay where the source put it, after the block comment on its last line.

### bnfmt formats some comments in lists differently a second time: a nested list's closing comment, and a comment in an empty `()` before results that span lines — 🟡 IN PROGRESS (claimed 2026-12-08, temp-4, self-drive batch; user: "yes, and take care of them in self-drive mode") 🟢 LOW (found 2026-12-08, temp-4, a review's fuzzing of the type-parameter fill; main the same)

- A list nested in a list, its outer closing comment after a trailing comma: inside ten nested `if x {` blocks, `var v
  Gx[Gx[int, any], G<39 x>[/* c<38> */ T /* c73 */, Tx] /* c75 */] // c<60>` first formats to `T, /* c73 */ Tx], /*
  c75 */` / `] // ...` -- the inner list breaking after its opener's comment, the outer closing comment not fitting
  before the `]` with the tail -- and a second time to `T, /* c73 */` / `Tx] /* c75 */] // ...`.  Where a closing
  comment goes is decided by whether it starts its line (closerBreakTail, writeGapComments, by OwnLine), which the
  first format changes.
- `func f(/* ccccc7586 */) G<40 x>[**T<40 x>, any, // l7587` / `int] {}` (names of 0 to 34 x's) first breaks after the
  `(` and a second time keeps the comment after it: results that span lines however they are laid out (here a line
  comment) get room for their first line as the source wraps them (sigTailLen), which the first format changes.
Fix: measure a closing comment without regard to whether it starts its line, and give results that span lines room for
their first line as they break wherever they can (from the width cap's column), not as the source wraps them.  Repros:
as written above (the first also as session scratch rev_c1/r2/p/nest2_2537.bn, not durable).

### bnfmt: what the non-idempotence work left open: a right-hand side's type arguments, a one-character last part — 🟡 IN PROGRESS (claimed 2026-12-02, temp-4; user: "go ahead and take on the 30 LOW bnfmt entries") 🟢 LOW (found 2026-10-23, temp-4, landing binate `ae0e0a63c`; pre-existing)

pkg/binate/check/check_instances.bn's right-hand side `table.NewTable[…](…)` will wrap its type arguments inline (`…,
instanceDeclHasher,` / `instanceDeclEq](`) at the next CHECK_TOOLS bump, where it moved to a continuation line only
because its inline form ran a byte past the cap; giving right-hand sides the fill measure's first-line rule instead
changes 330 tree files.  And making room for a tail can leave a one-character last part (`"hello worl"` / `"d"}, //
<85-byte comment>`).  Minor: trailWidth reserves nothing for a line comment after a block comment in a gap (`x, /* b
*/ // c`); a statement's leading `/* a */ // b` on a line of its own still prints as two lines (stable).

### bnfmt joins a slice's string-run low bound onto its head's line, past the cap — 🟡 IN PROGRESS (claimed 2026-12-02, temp-4; user: "go ahead and take on the 30 LOW bnfmt entries") 🟢 LOW (found 2026-11-10, temp-4, review of the slice break; pre-existing, bnfmt `bnc-0.0.17-pre3` does the same)

`v := g(<h×20>,` / `<e×68>)[` / `"<s×47>"` / `"xxxx":]` (the `[` alone in the source, the string run below it)
formats to `v := g(<h×20>, <e×68>)["<s×47>"`, one line 149 wide, with `"xxxx":]` below it.  The call joins its
arguments though the string run cannot make room after them.  Cause not yet known; a string run is written split or
merged by where it lands, so the head's measure of it is a first suspect.

### bnfmt lets a string run the source split across lines run past the cap as a slice's low bound — 🟡 IN PROGRESS (claimed 2026-12-02, temp-4; user: "go ahead and take on the 30 LOW bnfmt entries") 🟢 LOW (found 2026-11-11, temp-4, second review of the deep slice nest fix; since binate `9f34edb90`)

`x := g<36>(<a×20>, <b×12>)["<s×26>"` / `"tt":]` prints its first line 107 wide; main before `9f34edb90` wrapped the
call.  A slice's head measures its low bound by width alone (boundShare), which leaves a string run room for one
byte -- a run on one source line is split where it prints -- but a run the author split across lines prints its
first part as written.  36 of the second review's 12,514 probes.  Tried and rejected (2026-11-11): measuring such a
run by its first part brings back a reformat instability (a run on one line, split by the first format, is
measured by its first part by the second); printing the low bound by width alone too (the run written as one
literal, split where it lands) fixed these but left 4 non-idempotent probes (a function literal in the low bound)
and 14 past the cap (nested type-argument lists), and merged short runs (`"k" "d"` to `"kd"`) -- the user chose
the measure-only form.  A fix needs a measure of a split run that a second format reproduces.

### bnfmt keeps a head from wrapping for a line comment it cannot make room for — 🟡 IN PROGRESS (claimed 2026-12-02, temp-4; user: "go ahead and take on the 30 LOW bnfmt entries") 🟢 LOW (found 2026-11-11, temp-4, third review of the no-high-bound slice comment fix; pre-existing for lists and slices with a high bound, since binate `c17e85ff4` for slices without one too)

A line comment that must stay after an element, or after a slice's `:`, gets room in the reservation of what precedes
it (withTrail: when it fits after one byte on a continuation line).  When even the wrapped head cannot make that room,
the head's last element fits nowhere and stays where it is, so the code runs past the cap as well as the comment:
`_ = g(<h×24>, <w×24>)[<p×48>: // <l×31>` / `]` prints 144 wide, where wrapping `<w×24>` keeps the code at 79.
Tried (2026-11-11, not landed): giving the comment room only when a trial render of the head with it fits.
It keeps the code in the cap, but more comments kept in place then run past it: 130 of the slice reviews' probes wider than main, against 26.  The fix needs a
measure of the head's narrowest last line that agrees with how its lists wrap.

### bnfmt lets a block comment where a header has no legal break run past the cap — 🔴 NEEDS DECISION (asked 2026-12-03: move the comment, e.g. to the line above the declaration or after the `{`, or keep it in place past the cap) 🟢 LOW (found 2026-11-14, temp-4, review of the interface header comments)

A block comment where a header has no legal break -- after a type declaration's or an interface's name, before its
type or `{` -- stays on the line however long that makes it: `interface <an 80-character name> /* <a 40-character
comment> */ {` prints 133 wide (before binate `b8a91ad06` the comment went above the first method, 90 wide), and
`type <an 80-character name> /* <…> */ struct {` 142 wide (bnfmt `bnc-0.0.17-pre3` moves the comment, 99 wide).  A
line break there would end the declaration, so such a line fits only if the comment moves.

### bnfmt's type-parameter fill leaves a list past the cap around comments, an empty `()`, an alias that cannot break, and receivers — 🟡 IN PROGRESS (claimed 2026-12-07, temp-4, self-drive batch of the LOW bnfmt entries); was 🔴 OPEN 🟢 LOW (found 2026-12-03, temp-4, review of the type-parameter fill; each as wide as before the fill)

printSigTypeParams (binate `cdc8b93df`) fills a list by what follows each entry up to the next break, but: it counts
no comment -- before an entry (`…, /* c */ TT7 any](` 106 wide), between a name and its constraint (106), before
the `]` (101), after the `]` (`] /* c */ struct {` 101; `] /* c */ = Other[` 110); a function with an empty
parameter list reserves `(` as if the list could break after it (`…, TT7 any]() {}` 102); an alias reserves ` =`
though its type may not break there (`= Other[TT0]` 102, `= struct {` 104); a breakable constraint on the last entry
is measured to its first line but printed whole (103); and a receiver's type arguments (`func (rr *Tt[TT0, …,
TT12]) m() {}` 105) are not filled.  Each prints as wide as before the fill.

### bnfmt formats some parameter-list types differently a second time, or past the cap, around comments, structs and calls in array lengths — 🟡 IN PROGRESS (claimed 2026-12-02, temp-4; user: "go ahead and take on the 30 LOW bnfmt entries") 🟢 LOW (found 2026-11-24, temp-4, the reviews of the parameter-list width change; with binate `de0af0686`; the user: "File them, land without (Recommended)")

Of 17,216 generated files, binate `de0af0686` formats 9 differently a second time that its parent did not, and
leaves 7 a line past the cap that its parent kept in; not yet reduced but by shape:
- 3 signatures whose struct result the source wrote on one line (`func f(nnnnnnnnnn Box[Aaaa, Bbbb]) struct { a <70
  A's>; b int } {`), as in "bnfmt formats a signature whose one-line struct result expands after the `)`
  differently a second time";
- 3 in the reviews' sets with comments inside types: a struct with a field comment in a signature's results beside a
  function literal in an array length; a call with a comment in an array length (`aaaaaaa [len(/* cc */x)]Box[A,
  *func(int) A]`) beside function types with comments; and a struct after a function type's `...` with comments
  after it, which comes out with a trailing comma the second time;
- 3 non-idempotent and 6 past the cap with a function literal or a call in an array length in a parameter's type
  (`func(x *[]*[]B, y *func(… [Sssss{g(cc, func(q p.C) { a(); b() }, d), …}]@func(int, ...B) A) …`): such a
  type holds a block, which keeps its source's layout, so its renderings laid out by width alone (nodeItemStays) need
  not be what a second format measures; and a parameter whose function type has an array result with a call in its
  length (`bbbbbbbb @func(int, ...@func(int, ...B) Vec[int]) [len(len(<26 d's>))]B`) keeps its list on one line,
  112 wide, where the parent wraps it;
- 1 in a `cast` type operand, which takes no room for what follows it ("bnfmt prints a builtin with a type operand
  without wrapping").

binate `f1194e7e2` (the break after an array's `[`) adds one more of the third kind: q0047, a call holding a function
literal and a line comment in an array length after a function type's `...`, deep in a call's function literal,
whose array lengths break at other places the second time.

### bnfmt formats a signature whose one-line struct result expands after the `)` differently a second time — 🟡 IN PROGRESS (claimed 2026-12-02, temp-4; user: "go ahead and take on the 30 LOW bnfmt entries") 🟢 LOW (found 2026-11-24, temp-4, a sweep of signatures with long results, working on the parameter-list width entry; pre-existing, main the same)

`func f(nnnnnnnnnn Box[Aaaa, Bbbb]) struct { a <70 A's>; b int } {` / `return nil` / `}`: the parameter list leaves
room for the results' one-line form (sigTailLen, print_sig.bn), which can follow the `)` where it lands at the least
(closeLeast), so the parameter's type wraps; the struct then does not fit after the `)` and expands over lines.  A
second format reads the struct over lines, which it keeps (a struct's layout follows its source), and a signature's
own results measure it by its first line, ` struct {` (TestStructTypeMeasuredByItsFirstLine), so the parameter goes
back on its line.  Of 1,260 generated signatures and function types with struct results, main formats 189
differently a second time and binate `de0af0686` 12, all signatures (9 of them as main does): since that change a
function type's results are measured with the structs in them on one line (structsOneLine).  Measuring a signature's
own results so too fixes all 12 but reverses TestStructTypeMeasuredByItsFirstLine's rule (a signature whose struct
result the source wrote over lines would leave room for its one-line form, and its parameters could wrap for
it); the user kept the rule (2026-11-24, "Function types only (Recommended)").

### bnfmt formats some deep nests of slices differently a second time, around a high bound's break after its `:` — 🔴 OPEN 🟢 LOW (found 2026-11-23, temp-4, the review of the slice low-bound break; pre-existing, main before binate `303dc49d1` the same)

Two of that review's fuzz files format differently a second time, with main's bnfmt and the ones before binate
`303dc49d1` and `fd4f3a7fd` alike.  In the one below (reduced from the first, 927 bytes) the first format puts a
slice's high bound on a continuation line after `])]]:` (`(qqq… +` below it) and the second keeps it after the `:`
(`])]]:(qqq… +`), the operands below moving two tabs deeper.  Cause (2026-12-08, temp-4, which unclaimed the entry):
the first format splits the high bound's string literal to make room for the selector chain after it (`"sssssssss…"`
/ `"s"`, the one-character last part of the non-idempotence entry), and the second reads the split back as a run its
author broke across lines, which it keeps as written, so the bound spans lines wherever it goes and stays after the
`:`.  With a literal short enough not to be split (1 to 3 characters) the file formats alike a second time; from 10
characters on it does not.  The same root as the string-run entries: a split bnfmt makes reads back as one the author
made.
```
package "p"
func f(){aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa[((dxxxxxxxx))]
	switch aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa[cast(int,uyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy)]{}
	if aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa["ssssssssssssssssssss"[nxxxxxxxx[yq]]()["ssssssssssssssssssss"[pqqqqqqqq][(byyyyyyyyyyyyyyy)()]:cast(int,pzzz)()]]!=nil{}
	for aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa[gzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz[wqqq[hyyyyyyyy["s"]][wyyy()|sqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqq[:]:"sssssssssssssssssssssssssssssssssssssssssssss"[:]]:xzzzzzzzzzzzzzzz[xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx(("sssss"),qzzz[// lcllllllllllllllllllllllllllllll
		:])]]:((qqqqqqqqqqqqqqqqqqqqqqqqqq)+"sssssssssssssssssssssssssssssssssssssssssssss".dxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx).aqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqq]!=nil{}}
```

### bnfmt's operator chain moves a function literal to a continuation line for what follows its last line — ⏸ BACK-BURNERED (2026-12-08, temp-4, self-drive batch: needs a new measure, below; the attempts kept unlanded by temp-4) 🟢 LOW (found 2026-10-26, temp-4, working on the statement trailing-comment entry; pre-existing)

printBinaryWrapped keeps an operand on the line when binOperandWidth plus the operand's tail fits there
(print_chain.bn).  An operand that spans lines is measured by all its bytes, unindented, so the tail -- which goes
on its last line -- counts against the line the break is decided for: a function literal that ends a chain moves to
a continuation line when what follows it is long, as a line comment after it in a list is (`g(a, // c` /
`e((zzzzzzzzzzzzzzzzzzzzzzz + func() int { return hhhhhhhhhhhhhhhhhhhhhhh }).gggg), // <40 bytes>` breaks before
`func`; bnfmt `bnc-0.0.17-pre3` and the tree's).  Dropping the tail for an operand that spans lines when rendered
from column 0 is not stable: a literal written on one line renders on one line there and moves, and once it has
expanded it spans lines there and stays (tried 2026-10-26: two files of the scripts/bnfmt-check rv corpus became
non-idempotent).  The fix needs a measure that does not depend on how the source laid the operand out.
A statement's or group member's trailing comment is such a tail too (binate `cb6028078`): `m int = a * func(p int)
int {` … `} // <60 bytes>` breaks before `func`, for nothing (3 of the 3,000 files generated to review that commit).
A call whose lone name moves below its opener for what follows the list (binate `7f3478608`) spans lines the
same way: `total := base + computeTheAdjustedOffsetForTheCurrentFrameAndSlot(frame) // <41 bytes>` prints
`total := base +` / `computeThe…(` / `frame) // …`, where `total := base + computeThe…(` / `frame) // …`
fits (print_trail_test.bn pins the three lines).
Tried (2026-12-08, temp-4): leaving the tail out for an operand that spans lines where it would go, with its tail.  It
gives the three layouts above, but a call that spans lines only because it lands far right then stays and wraps inside
(`IsMultiReturnCall(` / `ins)`: TestChainNestedOperandSubWraps, which turns unstable), and a tail too long for any
line makes the trial render span where the print, which leaves such a tail out, does not (a 161-byte `total := ...`
line): 8 format tests fail.  Leaving the tail out only where the operand spans lines at the continuation line too (a
function literal) leaves 4 failing, TestChainTrialRendersGrowSlowly among them: the extra render at the continuation
column takes 2.4 million renderings 48 deep.  The fix needs a measure of whether an operand spans lines wherever it
goes that renders it at no other column -- a property of the operand (a function literal's body) rather than of a
rendering, or one the render cache already holds.

## bnlint rules, unused-entity checks & lint skips

### bnlint: flag a pointer-receiver method value on a composite literal (`S{…}.PGet`) — 🔴 OPEN (proposed 2026-09-30 by the review of the method-value fixes; decided: add later)

A pointer-receiver method value on an addressable composite literal captures the
literal's ADDRESS (`func.method-value.capture`: `*T` captures `&x`), and the
literal is a statement temporary (§18.4 `mem.temporary`), so the method value
reads freed fields once the statement ends — user error by the spec, but
inconsistent with `mk().PGet`, which captures a call result by value.  Likewise
`var p *S = &S{m: mkLeaf(1000)}`.  Flag a method value or `&` of a composite
literal whose result outlives its statement.

### bnlint: flag a capturing `*func` closure made in a loop and stored where it outlives the iteration — 🔴 OPEN (proposed 2026-09-30 by the spec review of the *func closure frame lifetime; decided: add later)

A capturing `*func` closure site has one record per frame (`func.closure.allocation`):
each evaluation re-captures into it, so every value the site produced sees the latest
captures.  `for i := 0; i < 3; i++ { fs[i] = func() int { return i } }` gives three
closures that all return 2.  Flag a capturing `*func` literal or method value inside a
loop whose value is stored into a variable, element or field declared outside the loop
body (or otherwise outlives the iteration), pointing at `@func` for independent
closures.

### Raw-slice escape: decide whether a BROADER best-effort escape lint is wanted — 🟡 NEEDS DECISION
The original framing ("demote the raw-slice escape TYPE ERROR to a linter rule")
is obsolete: there is NO type-check rejection for raw-slice escape (the checker
never rejected it), and a `raw-slice-return` LINT rule already exists (`lint.bn`,
landed `10d19369`) — but it only covers the `@[]T → *[]T` "drops the managed
wrapper" return case. **Open decision (user):** is a broader best-effort escape
lint wanted (return / store-to-outliving-field / assign-to-global of a raw slice
borrowing a local), or is the current narrow rule + "raw is an opt-in escape
hatch" sufficient (close this out)?

### `dangling-raw-borrow-of-temporary` lint rule (§9.7) — 🟢 LOWER PRIORITY (2026-09-03)
A concrete instance of the broader escape-lint decision above.  `var s *[]T =
make_slice(..)[:]` binds a raw slice to a borrow of a `make_slice(..)` TEMPORARY,
which spec §9.7 (`mem.temporary`) releases at end of statement — so any later use of
`s` is a use-after-free (programmer error, correctly NOT suppressed by the compiler).
This bit `conformance/439_iv_in_slice_raw`: benign on LLVM / native aa64 / native x64
(freed block not immediately reused), but corrupted on the native-arm32 bare-metal
no-free-until-teardown arena (freed backing reused; gdb-watchpoint traced the write to
rt.writeTags).  Fixed by owning the backing (`0d86fb9be`; write-up in
claude-todo-done.md).  A rule flagging a raw slice/pointer bound to a borrow of a
statement-scoped temporary and used past that statement would catch this class
statically — same family as `func-value-escape` / `iface-borrow-escape`.  Caveat:
`conformance/` is NOT in the lint scope today (hygiene lints compiler/stdlib source;
conformance is excluded as intentional fixtures), so catching it in 439-like tests would
ALSO need a decision to lint conformance.  Lower priority: §9.7 makes it programmer error
and owning the backing is the trivial fix.

## Hygiene checks: tier dependencies & file length

### `pkg/binate/types.bni` is at ~990 of its 1000-line cap — move a coherent group of declarations to a subpackage — 🔴 OPEN (found 2026-11-04, work-1, deep-nesting stage types/abi)

A package has one `.bni`, so making room means moving declarations out, as `check` and `types/abi` were.  The
deep-nesting stage types/abi added `BeginLayoutQuery` / `EndLayoutQuery` (980 -> 990 lines); user (2026-11-04):
"Add now, file a split todo".  Candidate: the ~160-line checker-support section at the end (`RetriedDecl` and the
other types the checker keeps in `types`) -- find what it holds and why it lives in `types` before moving it.
Later deep-nesting stages may need more `types` API, so do this before the next addition.
Waiting on it: the checker's restartHeldLayout (binate `f550149b5`) ends and begins the layout query it holds on each
type change, which starts a new layout generation only when no other query is open; a `types` call giving the open
queries' depth would let it fail loud instead of reusing stale layouts (review of the memoization stage).

### `print(42)` and friends: how do primitives implement interfaces? — DESIGN OPEN
- **Problem**: with the current rules, `int` (and other predeclared
  primitives) can't implement interfaces. Methods can only be
  declared on TYP_NAMED types (the receiver lookup in
  `check_decl_func.bn:resolveMethodReceiver` rejects `func (x int)
  ...` because `int` is TYP_INT, not TYP_NAMED). So a user-written
  `printIt(s *Stringer) { ... println(s.String()) }` can't accept
  a literal `42` — the user has to wrap with `type MyInt int` +
  impl, then write `printIt(&MyInt(42))`. That's a lot of
  ceremony for a basic use case.
- **Generics don't help.** A `printIt[T Stringer](t T)` call site
  still requires `T` to satisfy `Stringer`, so `int` would need a
  Stringer impl somewhere — same blocker as the non-generic case.
  Generics solve "extensible dispatch", not "primitives need to
  carry methods."
- **Today's escape**: `println(42)` works only because it's a
  compiler builtin — `bootstrap.println` synthesizes per-type
  formatting at the call site. Not user-extensible. The hack is
  documented as temporary in `feedback_println_hack.md`.
- **Two real options** (discussed 2026-05-07):
  1. **Language-blessed implicit interfaces.** The interface plan
     already lists `any` as a built-in implicit interface and
     reserves the mechanism for "small, closed, language-defined
     set" of others. Add `Stringer` (and possibly `Eq`, `Hash`,
     etc.) to that set — every type, including primitives, gets
     a synthesized impl from the compiler. Then a user-written
     `printIt(s *Stringer)` accepts any value uniformly.
     Cost: every iv gets a real vtable, even for primitives, and
     the language has to define the canonical formatting story
     for each primitive.
  2. **Standard-library carve-out for methods on universe types.**
     Allow a designated package (`pkg/std` or similar) to declare
     `func (x int) String() ...` even though `int` is a universe
     type. The carve-out exists only for the language's own std
     library; user packages still can't extend `int`. Closer to
     Go's `fmt.Println` model. Heavier carve-out but lets the
     std lib look like normal Binate code.
- **Lean (preliminary):** option 1 — the implicit-interface
  mechanism is already the named escape hatch, the formatting
  story for primitives is small + closed, and the result is
  user-extensible (their own types implement Stringer normally).
  But this is a real design call; needs a plan doc before
  shipping.
- **Not blocking**: today's `println(42)` carries the load.
  Revisit when generics land or when a user-written `printIt`-
  style function becomes pressing.

### Purely-value const extension (future language direction) — DESIGN, not started
Future direction split out of the (now-resolved) non-int-const mis-emit bug:
allow `const` of certain non-scalar but purely-value types (no storage, no
managed fields). Currently `const` is scalar-only (non-scalar → `errNonScalarConst`,
"use `var readonly`"); no `isPurelyValueType` predicate exists yet. A genuine
language extension, not a bug fix.

## Language-feature proposals

### A struct literal may name one field twice (`S{a: f(1), b: f(2), a: f(3)}`): is that an error? — 🔴 NEEDS DECISION (a spec question; found 2026-12-01, work-1, reading IR-gen's keyed-literal loop)

The checker accepts it, and IR-gen evaluates every value given for a field (in source order, fields in
declaration order) and stores the last: the literal above calls f(1), f(3), f(2) and gives a = 3.  The spec's
`expr.composite.struct` says a key naming no field is an error and is silent on a key given twice; an array
literal's repeated index is an error (conformance spec/13-expressions/046_err_array_lit_index_dup).  If a repeated
key is to be an error, the checker's checkStructLit reports it (a table of the keys once a literal has many);
either way the spec says which.

### Switch `fallthrough` — proposal
- Not in the current grammar (`grammar.ebnf`). Binate switch cases are implicit-break (Go-style), but there's no opt-in for Go's `fallthrough` keyword.
- Would add one reserved keyword, one AST statement kind (`STMT_FALLTHROUGH`), and one IR lowering (branch to the next case's entry block, skipping its case-value check).
- Before implementing: decide whether we want it at all. Arguments for: matches reader expectations from Go, lets users avoid duplicated bodies across related cases. Arguments against: rarely needed in practice, adds a new keyword for a small ergonomic win, forces the type checker to recognize terminators beyond `return`/`panic` (termination analysis already inspects case bodies for bare `break`).
- Likely a decline unless a concrete use case comes up, but worth capturing as a live option.

### Termination analysis — labeled break
- Missing-return check (test 245) uses Go-style termination analysis simplified: RETURN terminates; `panic(...)` terminates; BLOCK terminates if last stmt does; IF terminates if both branches do; FOR with no condition and no `break` in body terminates; SWITCH with default and all cases terminating (no break) terminates.
- **Labeled break**: Binate currently has no labels. If/when we add them, termination analysis needs to track labels — a `break L` inside a nested for doesn't break the inner for (contrary to the current "any break disqualifies enclosing for/switch" rule). Revisit when labels are on the table.

### Conformance harness: a test gets ONE search root — `pkg.resolve`'s multi-root facets are untestable — 🟢 OPEN (from the Ch.16 review, 2026-06-19; rest of that entry landed 2026-09-27)

The runner prepends a single test root (`binate-paths.sh --prepend <test dir>`), so two `pkg.resolve`
facets cannot be exercised: the `.bni` and the impl directory resolved on INDEPENDENT search paths
(a `.bni` under one root, its impl dir under another — `spec/16-packages/012`), and
`pkg.resolve.public`'s public-vs-local packages living under DIFFERENT roots (`013`).  Both tests now
say so in their comments.  Closing it needs a harness extension — e.g. an optional second root
directory inside a multi-file test (`NNN_name/root2/`) that every runner prepends as well — then a
test per facet.  (Annex C, where the spec plan says untested rules are to be listed, is still an
unauthored stub.)

### Observable optimizations and UB policy — broader question
- Surfaced while planning const: allowing the compiler to allocate
  a shared static global for all-const composite literals is an
  optimization observable via raw-pointer comparison (`&a[0] ==
  &b[0]` where `a`, `b` are both `"hello"`). The const plan accepts
  this as UB rather than either blocking the optimization or
  carving out precise "same-literal-text gives same address"
  semantics.
- Same class as the refcounting move optimizations that are already
  observable via `rt.Refcount(...)` without a nailed-down spec.
- **Broader question**: do we want a general policy of "these kinds
  of observations are UB, the compiler may optimize across them",
  written up somewhere authoritative? Candidates for the same UB
  bucket: literal address identity, refcount timing, struct padding
  bytes, uninitialized-memory reads of stack-allocated vars. The
  alternative (fully specified observable behavior) is probably
  incompatible with small-target codegen goals.
- Not urgent — we're already making these trade-offs silently. A
  short design note ratifying the policy would be useful when a
  future optimization / feature forces the question.

### Secondary specs — testing + stdlib (primary spec is written) — 🟡 OPEN
The **primary** language spec is **written & maintained in `docs/spec/`** (21 chapters +
Annexes A-D, canonical `binate.ebnf`, rule-ID apparatus; reconciled as features land) — moved to
the done log ("Primary language spec — WRITTEN"). Philosophy: `claude-notes.md` § "Language
specification — primary spec is minimal — DECIDED". Remaining, both **NOT started**:
- **Minor secondary spec — testing**: the `_test.bn` packaging convention + `pkg/builtins/testing`.
  May fold into the primary; TBD.
- **Major secondary spec(s) — stdlib**: I/O, containers, formatting, string utilities, etc. —
  probably split by area.

Artifact when writing begins: alongside `docs/spec/` or `explorations/spec-*.md`. (The `pkg/rt`
review below still gates finalizing §20.2's normative surface, currently Draft.)

### pkg/rt review — decide runtime vs. stdlib vs. internal
- Today `pkg/rt` is a grab-bag of runtime helpers, refcount
  primitives, allocator wrappers, bounds-check stubs, etc.
- For the primary spec to nail down "what the runtime contract
  is," `pkg/rt`'s surface needs a review: classify each member as
  **stay** (truly language-runtime, normative in the primary
  spec), **move** (standard-library-shaped — belongs in a stdlib
  package, out of `pkg/rt`), or **make-internal** (only used by
  the language implementation itself, no `.bni` export).
- Output: a classification of `pkg/rt` members + a follow-up
  cleanup plan (a `plan-*.md` doc under `explorations/`). The
  cleanup itself is separate work and can be sequenced
  independently — what's important first is the *classification*,
  which unblocks the primary spec writeup.

## Codegen & backend (non-func-value)

- **Native backends: per-op guards on a malformed instruction silently emit nothing** — 🔵 OPEN (found
  2026-10-07, work-3, while making unresolved operands and slots fail loud).  About 70 `if len(ins.Args) < N {
  return }` and 11 `TypeArg == nil` / `Typ == nil { return }` guards across `pkg/binate/native/{x64,aarch64,arm32}`
  drop the instruction without a word when an op arrives with too few operands or no type.  The IR verifier
  (`pkg/binate/irbuild/verify.bn`) checks block structure, phi ownership and constant ranges but not operand
  counts, so nothing proves those inputs impossible.  Fix: check each op's operand count and required types in
  the verifier (then the guards are dead and can go), or make each guard record `a.SetError`.

- **IR: bounds-check and div-check elimination and the inliner leave fault pads that nothing enters** — 🔵 OPEN
  (found 2026-11-14, implementing the pad prune of binate `1a4750ed3`; checked by both reviews).
  `iropt.pruneFaultPads` runs only where a pass drops a block (mem2reg, fold_branch, thread_jumps).  A pass that
  removes the last op landing in a pad leaves the pad in `f.FaultPads`: bce-const / bce-loop / bce-redundant
  (`OP_BOUNDS_CHECK`), div-check elimination (`OP_DIV_CHECK`), the inliner's call splice (the call-site pad, when
  the callee has no fault op of its own and no other op shares the pad) and its `dropOrphanedStackChecks`
  (`OP_STACK_CHECK`).  Such a pad never runs and its operands stay values of `f.Blocks` (the removed op's block
  stays), so it is no error, but its uses still count: DCE roots every value a pad reads
  (`markDeadValueRoots(f.FaultPads, …)`, `iropt/dce.bn`), and the VM gives a load a pad names a copy of its own
  rather than reading it in place (`padUsesValue`, `vm/lower_func_helpers.bn`).  Every pruning pass runs before
  div-check elimination and BCE (`iropt/opt.bn`), so those orphans always survive, at every level and in the VM
  (`VMOptConfig` turns on mem2reg, div-check elimination and the three BCE passes).  Fix: prune them -- e.g. one
  `pruneFaultPads` call after bce-redundant, before DCE (every one of these passes runs before it), or a call in
  each pass when it removes an op that carries a `PadBlock` (the walk reads every instruction of f) -- with tests.

- **IR: an `addInstr` after a pass that rebuilt `blk.Instrs` brings back what the pass removed** — 🔵 OPEN (found
  2026-11-14, review of the pad prune; by reading).  `irbuild.addInstr`, `EmitEntryAlloc` and `EmitAllocAt`
  (`irbuild/emit_core.bn`) push onto `blk.InstrsVec` and reset `blk.Instrs` to its items.  Several passes set
  `blk.Instrs` to a new list and leave `InstrsVec` holding the old one -- bce-const, bce-loop, bce-redundant,
  div-check elimination, LICM, fuse-madd, sink-extract (`iropt/opt.bn` and their files), the inliner's
  `dropOrphanedStackChecks` (`iropt/inline_calls.bn`) and phi elimination (`iropt/ir_phi_elim.bn`) -- and their
  docs warn that no pass appending through `addInstr` may follow them.  An append afterwards would restore every
  instruction they removed or moved out of the block.  Nothing appends after them today; only the pass order
  keeps it so (others -- DCE, copy-prop, dead-slot, dead-store, thread_jumps -- keep `InstrsVec` in step).  Fix:
  in those three emitters, when `Instrs` is not the builder's view, start a new builder from `Instrs`, keeping
  what the old one holds allocated as long as the function (a phi entry's `Val` is a raw pointer, as with dropped
  blocks), and drop the ordering warnings, with tests.

- **Native, LLVM and VM: the operand-ownership check's follow-ups** — 🟡 IN PROGRESS (claimed 2026-11-26; user
  2026-11-26: "2. yes, I think so; 3. yes") (the check is binate `12c077301`, made cheaper by `d51eb51ab`; see the
  done log).  (a) Proposed, user decision pending (asked 2026-11-27): record f's parameter refs in the id array too
  -- after the instructions, each `OP_PARAM` item of `f.ParamRefs` whose id is one of `f.Params`' ids, into an empty
  slot (a ref whose slot an instruction holds keeps the slow path, so the verdicts and messages stay) -- with the
  refs fetched once per function again.  With mem2reg on (the VM's default, and -O2) about 200,000 operands of
  cmd/bnc are parameter refs; each misses the id test and costs ~134 instructions on the miss path, against ~12 for a
  hit; by the profile that would take the VM from 0.18% to about 0.14% of its run (callgrind; the lazy fetch now in
  the tree avoids 0 fetches at -O0 and 18 at -O2 and in the VM, and costs 1.5-1.9M instructions).  (b) Reject two of
  f's instructions sharing an id (an unread duplicate silently overwrites the live value's register or slot on native
  and the VM; LLVM rejects it; the id array already sees it), and make `irbuild.NewParamRef` panic on a parameter
  that is not one of f's (a ref has no link back to its parameter, so the check cannot tell another function's
  parameter under one of f's ids); if either fires on a valid program, that producer is a bug to raise.

- **Checker rejects valid alias uses in const / untyped-literal contexts** — 🔵 OPEN (found
  2026-09-26).  Spec type.alias.transparency: an alias is its target in every context.  But with
  `type I8 = int8`: `type N I8; fn(-5)` / `var n N = 3` → "cannot assign untyped int to N" (while
  `type M int8; fm(-5)` compiles), and `const C I8 = -5` → "const `C` requires a scalar type".  Same
  for float32/float64 aliases.  Not root-caused (checker's untyped-constant assignability and
  const-type checks don't resolve the alias under a named type).
- **LLVM arm32-baremetal at -O1+ can't link any program: undefined `__aeabi_memclr`** — 🔵 OPEN
  (found 2026-09-26).  At -O2 clang lowers a zeroing in `rt.rtFormatInt` to `__aeabi_memclr`, which
  runtime/baremetal_arm32/aeabi_*.s doesn't provide; -O0 links and runs.  CI's -O2 lane has no LLVM
  arm32-baremetal shard, so it's unseen.  Fix: provide `__aeabi_memclr` (+ `memclr4/8`, `memset*`,
  `memcpy*` family as needed) in our arm32 runtime asm.

### Big-endian CODEGEN — deferred (no BE target exists yet) — 🟡 DEFERRED
The Ch.7.13 layout follow-ups (`type.layout.funcval-order-hardening` + the
`type.layout.byte-order` decision / `TargetInfo.BigEndian` field + little-endian-only
assert) are ✅ DONE & LANDED — see [claude-todo-done.md](claude-todo-done.md). What
remains: actual big-endian byte-EMISSION (object writers, `ir.DataGlobal` int terms,
`bit_cast` / the representation builtins) for a future big-endian / cross-endian
target. `SetTarget` currently `panic`s on a big-endian target, so there is no
silent-wrong-code risk meanwhile; do this when such a target is actually needed.

### debug info: an inlined callee's lines are written in the caller's subprogram, with no inlinedAt — 🟡 IN PROGRESS (claimed 2026-12-07, work-7/session ff6d76c5, self-drive batch 2); was 🔴 OPEN (minor: -g -O1 line tables; found 2026-12-07, work-3's review of the statement-line change; pre-existing)

The inliner keeps an inlined instruction's own line and gives the call's line only to one with none
(iropt/inline_calls.bn's clone: `if c.Line <= 0 { c.Line = callLine }`), and the LLVM backend writes every
instruction's `!DILocation` in its function's own scope with no `inlinedAt` (pkg/binate/codegen writes none).  So
at -O1 a step, a breakpoint or a backtrace in inlined code shows the callee's line numbers as lines of the caller.
Since a statement's branches and jumps carry its line, an inlined callee's control flow does too (it took the call's
line before).  Fix: write an inlined instruction's location in the callee's DISubprogram with `inlinedAt` the
call's location (the inliner records which call each cloned instruction came from), with an e2e lldb test of a
breakpoint and a backtrace in an inlined function.

### lldb finds no Binate function by name: `b main.add` and `b add` resolve nothing — 🔴 OPEN (found 2026-11-14, work-3)

- The LLVM backend names a function's DISubprogram by its qualified name (`name: "main.add"`, linkageName
  `bn_F1_4_main1_3_add`).  lldb resolves `breakpoint set -n main.add` (and `-F main.add`) to nothing, and `-n add`
  only to other libraries' `add`; only the linkage name works (e2e/debug-info-lldb.sh uses it).  Fix to be worked
  out: probably name the subprogram `add` inside a DW_TAG_namespace for the package (the form lldb and gdb look up a
  qualified name in); check both debuggers, and how a package path's segments map to scopes.

### DWARF debug info — finer-grained source positions (open-ended, low priority) — 🟡 OPEN

The DWARF foundation + full type coverage are done (archived in [claude-todo-done.md](claude-todo-done.md):
`-g`, DICompileUnit/DIFile/DISubprogram, per-function DISubroutineType, DILocalVariable for
locals + params, and DIBasicType/DICompositeType/DIDerivedType covering scalars, pointers,
structs, slices, managed-slices, interface-values, function-values, arrays, named typedefs).
The one remaining, open-ended piece:
- Thread source positions through more IR-gen sites (statements, assignments, calls) for
  finer-grained `DILocation` — today only `genExpr` threads `.Line`; most emission sites rely
  on coarse statement-line backfill. No columns.
  One case the backfill misses outright: an instruction inserted into the entry block after it
  stops being the block statements end in (a closure's frame-record alloca, EmitAllocAt at
  FrameRecordAt, after a nested `if ... return`) is never stamped, so its `!dbg` names line 1
  (found 2026-11-23 by the review of the line-stamping change; main does the same).
- No `llvm.dbg.value` (only `dbg.declare` for allocas).

### The native backends emit no debug info: implement DWARF in them — 🔴 OPEN, unclaimed (scoped 2026-11-13, work-3; paused, user: "let's go back to the release items for now"; claim released 2026-11-26, user: "Release the claim"; not a release blocker -- user: "I don't think we need to block release on native debug info"; plan: plan-native-dwarf.md) MAJOR (found 2026-11-07, work-3, checking bare-metal `-g` links; user: "if native backends indeed produce no debug info (double check this), then: (a) this is a MAJOR TODO to implement DWARF, (b) yes, we should reject")

All of the DWARF above is the LLVM backend's (LLVM debug metadata).  `-g` reaches only codegen.SetDebugInfo and
clang's `-g` (cmd/bnc/compile.bn applySwitches; main.bn / test.bn's links); no native package reads it.  Checked
2026-11-08 on every native target (aarch64-darwin, x86_64-darwin, x86_64-linux, aarch64-linux, arm32-linux,
arm32-baremetal): the objects of a `-g -c --backend native` build -- main and dependencies alike -- carry no debug
sections, where the LLVM backend's carry them in 7-8 of 7-9 objects.
- (a) MAJOR: DWARF emission in the native backends (line tables first: `.debug_line` from the IR's source
  positions, then subprograms, variables and types, as the LLVM backend has), on all three architectures.
- (b) Until then bnc rejects `-g` with `--backend native` rather than ignoring it: done (binate `44972c53c`).

### Static-managed sentinel — deferred follow-ups (optimizations, not correctness) — 🟢 LOW
Follow-ups split out of the (now-done) static-managed sentinel landing:
- **String-literal null-backing unification**: can the string-literal
  `backing_refptr = null` immortality trick (`emit.bn`) be unified under the
  negative-refcount sentinel? Representation can plausibly unify; the nil-check
  itself can't be dropped (it guards genuinely-nil `@` values). Repr cleanup.
- **ClosureRec-as-sentinel**: the VM's shared per-callee non-capturing-`@func`
  `ClosureRec` (`vm_exec_funcref.bn`) is a static, never-freed managed object.
  The premature-free CRITICAL was already fixed symmetrically (conformance 528);
  making the shared `ClosureRec` an immortal sentinel would remove per-instance
  refcount churn on a shared singleton. Optimization, not a correctness gap.

### relro section infra (`__DATA_CONST` / `.data.rel.ro`) for relocatable read-only data — 🟡 OPEN (follow-up from DataGlobal Inc 4b)

Today every **relocatable** read-only blob — the `_Package` descriptor node, the
info-node tables, the backing arrays, all vtables, the string `.ms` managed-slice
header — stays in writable `data` rather than rodata, because Mach-O rejects
relocations out of `__TEXT,__const` (text-relocs) and the object writer has no
relro section.  These blobs are logically immutable after load; leaving them
writable is a hardening gap (a stray write corrupts a descriptor/vtable instead of
faulting), not a correctness bug — `DataGlobal.ReadOnly` already routes
non-relocatable read-only data (e.g. string bytes) to rodata correctly.

**Fix:** add a relro section — Mach-O `__DATA_CONST,__const` + ELF `.data.rel.ro`
(`SHF_ALLOC|SHF_WRITE`) — and route relocatable `ReadOnly` `DataGlobal`s there so
they become read-only-after-load (the dynamic loader applies relocations, then the
page is remapped read-only).  This is a new object-writer feature
(segment/section/load-command emission); verify on both formats + arm32.  Low
urgency (no current miscompile; the writable placement is safe, just unhardened).

## Testing: harness, runners & conformance coverage

### Conformance harness: `pkg0.testing` `--test`-only rules are not conformance-testable

1. **GAP (harness limitation, not a defect) — `pkg0.testing.testfunc` + `pkg0.testing.run` are not
   conformance-testable.** Both require the `--test` discovery/execution runner (`cmd/bnc --test` /
   `cmd/bni --test`); `conformance/run.sh` only runs ordinary programs (no `--test` plumbing). They
   are exercised by the unit-test suite, not conformance. Closing them would need a test-runner mode
   added to the harness. Left as documented coverage gaps (Ch.20 is 18/20). Candidate for an
   `untestable`/`framework` reclassification in `extract-rule-ids.py` (a denominator decision).

### Better test-mode/target annotation than `.xfail` (unit + conformance)
- We lean on `.xfail.<mode>` files to mark tests that can't run in a
  given configuration (e.g. `pkg-builtins-rt.xfail.builder-comp-int*`
  because rt is native-only in the VM; the `__c_call` conformance tests
  498/500/527/530 xfailed in every VM-leg mode). But "expected to FAIL"
  is the wrong semantics for "not APPLICABLE here" — these tests are
  *bnc-only* / *vm-only* / *target-specific* by nature, not regressions.
- **Want**: a first-class annotation (in the test source or a manifest)
  declaring a test's applicable modes/targets — `bnc-only`, `vm-only`,
  per-backend, per-target — so the runner *skips* inapplicable configs
  cleanly and reserves `xfail` for genuine known-failures. Would also
  let `__c_call` tests declare "compiled-only" honestly instead of a
  fan of per-mode xfail files.
- Surfaced 2026-06-03 by the drop-libc / native-only-rt work.

### Test runner improvements
- **Better filtering (individual test functions)**: ability to specify individual test functions, not just packages (e.g., `run.sh boot-comp pkg/ir TestFoo`).
- **Timeout/hang handling**: better and/or automatic detection and handling of tests that hang.
- **Parallelization**: consider running test packages in parallel within a mode.

### Build out e2e testing
- We have unit tests (per package) and conformance tests (language
  semantics). What we don't have is a place for **end-to-end tool
  integration tests** — checks that the CLI/loader/runtime wiring
  works the same way across all four tools that load Binate
  packages: `bootstrap`, `bnc`, `bni`, `bnlint`.
- **What's landed (2026-04-30):**
  - Two scripts: `e2e/split-paths.sh` (the original — `-I`/`-L`
    cross-tool contract; covers Stage 1–6 of the package-search-paths
    plan) and `e2e/repl.sh` (9 cases for `bni --repl`: basic call,
    multi-stmt, error recovery, multi-line for-block, braces in
    string literal, plus four Tier 2 cases — func persists, cross-
    decl call, type rejected with diagnostic, bad body recovery).
  - CI hookup at `.github/workflows/e2e-tests.yml` — matrix-
    discovery via `ls e2e/*.sh`, one runner per script, `fail-fast:
    false`.  Standard checkout layout (binate + bootstrap as
    siblings) matches what the scripts assume.  New e2e scripts are
    picked up automatically.
- **Unique challenges this dir still has to solve over time:**
  - **4 tools, not 1.** A single feature (like `-I`/`-L`) needs to
    be exercised on each tool independently, since each parses CLI
    flags separately and threads them into the loader differently.
  - **Multiple build/run modes for the binate-written tools.** bnc,
    bni, and bnlint can each be exercised through several pipelines:
    bnc via boot-comp / boot-comp-comp / boot-comp-comp-comp /
    boot-comp_native_aa64; bni via boot-comp-int / boot-comp-comp-int;
    bnlint via the same chains as bnc. Note that bni cannot be
    interpreted directly by the bootstrap (cmd/bni imports pkg/vm,
    whose float literals the bootstrap lexer doesn't recognize) —
    bni really has to be built via boot-comp first.
    Full e2e coverage of "feature X works" multiplies tools × build
    modes — easily 10+ runs per feature. We don't necessarily want
    that today; figuring out which slice is worth the cost is part
    of building this out.  Today both shipping scripts pick a
    single mode each (split-paths covers all four tools at their
    "default" build path; repl uses boot-comp bni).
  - **Fixture management.** Conformance tests share a single root;
    e2e tests like split-paths need disjoint fixtures, ad-hoc temp
    dirs, optional checked-in subtrees. No standard pattern yet —
    both current scripts use `mktemp -d` + `trap rm -rf` and inline
    `cat <<EOF` heredocs for fixture files.
- **Why these scripts are useful motivating examples:**
  - **split-paths**: the `-I`/`-L` feature is something `bootstrap`,
    `bnc`, `bni`, and `bnlint` should all support **identically** —
    a deliberate cross-tool contract.  e2e is the only layer where
    that contract can be observed directly.
  - **repl**: the `bni --repl` PoC is a multi-stage user-facing
    flow (load module → drive prompt via stdin → check banner +
    prompts + results byte-for-byte).  No unit test could easily
    exercise the full input-to-output transcript; e2e is the right
    layer for "the REPL works end-to-end".
- See [`plan-package-search-paths.md`](plan-package-search-paths.md)
  for the spec `e2e/split-paths.sh` validates and
  [`done/plan-repl.md`](done/plan-repl.md) for what `e2e/repl.sh` covers.

### (b4) Differential harness v3 — port `gen-diff-scalar.py` to Binate (dogfood) + flavor B — NOT STARTED
- **Context**: the property-based differential value-correctness harness
  (`conformance/matrix/scalar-diff`, oracle = spec) is realized through v2 —
  shifts, conversions, arithmetic, comparisons, bitwise; 123 cells / 5415
  tuples; generator `conformance/gen-diff-scalar.py` (Python). See
  `done/plan-differential-testing.md` (phasing item 3) for the full design.
- **v3 scope** (the remaining phase):
  1. **Port the generator to Binate** — rewrite `gen-diff-scalar.py` as a `.bn`
     program so the harness dogfoods the language on a real codegen-shaped task
     (LCG, two's-complement oracle, bit-pattern formatting). Keep the emitted
     cells byte-identical so the existing `.expected`/`.xfail` set and
     `--check` idempotence carry over unchanged.
  2. **Flavor B (optional, for the highest-volume ops)** — one self-checking
     `.bn` per op that loops an embedded `(inputs, expected)` table and prints
     `mismatch i: got… want…`, denser than the current static-cell flavor A and
     debuggable on failure (flavor A shows *which* tuple, not the wrong value).
     Decide per op once flavor A shows which need the volume.
  3. **Sample-size knob** — a fixed, seeded count parameter so coverage can be
     dialed up without touching the generator logic.
- **Why**: dogfooding is the highest-leverage *process* check (the OOM, the
  `@func`-dtor crash, the shift bug all first surfaced by compiling real Binate
  programs); porting the generator turns the harness itself into one more such
  program. Not urgent — v1/v2 already give the value coverage; v3 is the
  dogfood + debuggability upgrade.

## Standard library & libraries

### Standard library design
- Candidates: growable collections (Vec[T], Map[K,V] post-generics), I/O abstractions, string utilities, formatting
- CharBuf is implemented (pkg/buf); broader stdlib design should inform future collection APIs

### Expand `pkg/slices` beyond `Append` — opportunistic
- `pkg/slices.Append[T]` is the only generic helper today.  Natural
  additions when call sites demand them (don't add speculatively):
  - `Concat[T](a, b) @[]T` — for the managed-slice + managed-slice
    shape.  `bootstrap.Concat` covers the char-slice case but is
    raw-slice-typed.
  - `Filter[T, P]` / `Map[T, U]` — block on closures or func-value
    params; only worth it once those constraints land properly.
  - `RemoveLast[T](s) @[]T` — `popLoading`-style pattern (rebuild
    minus last occurrence) repeats per element type.
  - Don't pre-add a kitchen-sink set — let the first 2-3 call
    sites pull each helper in.
- **Survey 2026-05-28** of the BUILDER-compilable tree: none of the
  above clears the "2-3+ same-shape sites" bar at the moment.
  Concrete numbers found:
    * `Concat[T]` over two managed slices: 0 sites; the only
      `Concat` callers all funnel through char-specialised
      `bootstrap.Concat`.
    * `Contains[T]`: 4 candidate sites (`containsTypePtr` /
      `containsName` / `containsPkgName` / `containsStr`) but each
      uses a different equality (Identical / charEq / streq), so
      collapsing them needs func-value comparators or method-based
      equality — gap.
    * `Reverse[T]`: 1 site (loader `popLoading`).
    * `RemoveLast` / `RemoveByValue[T]`: 1 site (also loader
      `popLoading`, but it's "rebuild minus *streq match*", which
      is `RemoveWhere` shape — not a pure index/value remove).
    * `Copy[T]` one-liner: 2 sites; most slice-copies in the tree
      are inlined in larger functions.
  So no new helper to add right now without going speculative.
- **The real next pkg/slices step** the survey surfaced: 168
  `slices.Append[T]` calls live inside `for` loops, i.e. O(n²)
  builds.  Folding those into a growable container with amortised
  O(1) append (a `Vector[T]` / `Builder[T]` shape with capacity
  tracking) is a substantive design, not a quick add — file it for
  later when the surface is being intentionally pulled into a
  proper stdlib effort.

### `pkg/std/time` has no clock — no `Now()`, no `Sleep` — 🟡 OPEN (2026-08-02)

`time` can build a `Point` only from `FromUnix`, and the sole Point that comes
from outside the program is a file's `ModTime` (`os.Stat`).  Nothing in the
stdlib reads the current time: there is no `time.Now()`, and `pkg/std/os/sys`
(the libc-syscall layer, which is where such a primitive would enter) exposes no
`clock_gettime`/`gettimeofday`.  There is no `Sleep` either.  So a program cannot
time itself, stamp an event, seed from the clock, or wait.

What it needs: a `sys` entry point over `clock_gettime` via `__c_call`, a
`time.Now() Point` on top of it, and the bare-metal variant failing with
`errors.Unsupported` like the rest of the os family.  Wall-versus-monotonic is a
real design call, and `Point`'s own doc comment already frames it ("carries no
clock identity"): a monotonic reading is not on the same timeline as a wall-clock
one, so decide whether monotonic gets its own type or `Now()` is wall-only.
`Sleep` (`nanosleep`) is a separate, smaller addition.  Found while writing the
standard-library example series in binate/examples — the planned `time` example
can only do arithmetic over constructed Points and file mtimes.

### `os` errors carry only the op, not the failing path (P3)
`pkg/std/os` `failErrno(op)` renders e.g. `"open: not found"`, but
plan-std-error-hierarchy.md §7 specifies context `(path, op)` —
`"open /etc/foo: not found"`. The path is available in `OpenFile`'s `name`
param (Create/Open delegate to it); `read`/`write`/`seek` operate on an fd and
have no path, so op-only is correct there. Add the failing path to the open
family's error context (e.g. a path-aware wrapper, or `failErrno(op, path)`).
Deferred 2026-06-11 (user: op-only acceptable for now) — low impact (message
richness, not classification). Tests: extend the `TestOpen*Classified` cases
to assert the path appears in the rendered message.

## Package management & search paths

### A deployed toolchain finds no packages of its own — which blocks `#!` scripts — 🟡 OPEN (2026-08-02)

`bni` and `bnc` have no default search path at all.  A released bundle's
`bin/bni` does not consult its sibling `lib/`, so even a script that imports
nothing fails on the core packages every program needs:

    $ bni -x noimports.bn
    package "pkg/bootstrap" not found
    package "pkg/builtins/lang" not found
    package "pkg/builtins/reflect" not found

Every invocation therefore has to pass the whole `-I`/`-L` formula, which is why
every caller shells out to `binate-paths` first.  For a shell script that is
merely verbose; for a **shebang** it is fatal.  A `#!` line must be literal — it
cannot compute anything — and the kernel truncates it at ~256 bytes (Linux).  A
bundle in the standard cache location already yields `-I` of 264 chars and `-L`
of 353: each one alone exceeds the cap.  So `bni -x` (spec §17.3.1) works only
for a caller who can shorten the paths first: `e2e/shebang-exec.sh` symlinks
every search-path component to a one-character name, which no real script can do.
The shebang feature is effectively unusable as shipped.

Fix — either, ideally both:

- **A default root relative to the executable.**  A tool at `<prefix>/bin/bni`
  defaults its search paths to `<prefix>/lib` (exactly the bundle layout), so an
  installed toolchain works with no flags at all and `#!/usr/bin/env -S bni -x`
  becomes a complete, portable shebang.  Explicit `-I`/`-L` still override.
- **The env-var fallback** (`BINATE_PACKAGE_INTERFACE_PATH` /
  `BINATE_PACKAGE_IMPL_PATH`) — the Stage 7 entry below.  It helps a caller who
  controls the environment, but does not rescue a script someone else runs, so it
  does not substitute for the default root.

Found while writing the standard-library example series in binate/examples (a
`scripting` example must stamp a runnable script with shortened paths rather than
ship one that runs).

### Package manager — sketch a design
- We don't have one yet. The current model is "everything lives under a
  root directory; `-I` and `-L` point the loader at extra search paths."
  Fine for the toolchain and a handful of conformance fixtures; doesn't
  scale to "I want to depend on `someone/foo` at version vX."
- Questions a sketch should answer:
  - Naming: are packages identified by URL (`github.com/...` Go-style),
    by a registry name, by a flat namespace? Interacts heavily with the
    package path conventions, decided in [`pkg-layout-spec.md`](pkg-layout-spec.md).
  - Manifest file format and location (`binate.toml` / `bn.mod` / TBD).
    What does a minimal valid manifest look like?
  - Dependency resolution: version constraints, lockfile, MVS vs SAT,
    handling of mutually-incompatible transitive deps.
  - Vendor / cache layout: per-project, per-user, or system-wide.
    Reproducibility story.
  - Binary artifacts vs. source: tied to the existing IMPL_PATH split
    (compiled `.o` / `.a` distribution vs. source) — see
    "Package path: binary artifacts on IMPL_PATH (Stage 8 / Phase 2)"
    below.
  - Interop with `.bni` distribution: the loader already treats `.bni`
    and impl as independent search paths; the package manager must
    respect that.
  - Bootstrap path: how does the bootstrap interpreter find packages?
    Probably "vendored copy in tree, no resolver." Confirm that's the
    right answer.
  - Out-of-tree builds: where do build artifacts go? How does the
    package manager interact with `--build-dir`?
- Output: a plan doc in `explorations/` (e.g. `plan-package-manager.md`),
  not implementation. The path conventions are already ratified in
  [`pkg-layout-spec.md`](pkg-layout-spec.md); this sketch builds on them
  (esp. its "Package manager interaction" section).

### Package path: env-var support (Stage 7)
- Add `BINATE_PACKAGE_INTERFACE_PATH` / `BINATE_PACKAGE_IMPL_PATH`
  (long names match `LD_LIBRARY_PATH`/`PYTHONPATH` style; aliases TBD)
  as the fallback when CLI flags are absent.
- The old gate (adding `bootstrap.Getenv`) is **gone**: `pkg/std/os/sys.Getenv`
  ships as of bnc-0.0.12.
- The old rationale for deferring — "direct shell invocations can construct CLI
  arguments" — does not hold everywhere: a `#!` line is literal and length-capped
  and can construct nothing, so it cannot build the `-I`/`-L` formula.  See the
  "A deployed toolchain finds no packages of its own" entry above; a default root
  relative to the executable is the stronger fix, with this as the override.
- See [`plan-package-search-paths.md`](plan-package-search-paths.md)
  § "Env vars".

### Package path: binary artifacts on IMPL_PATH (Stage 8 / Phase 2)
- Once we have a stable per-package ABI/linker contract: accept
  `.o`/`.a`/`.so` files on `IMPL_PATH` as alternatives to `.bn`
  source. `hasImplFiles(dir)` becomes "has at least one of {.bn, .o,
  .a, .so}". Precedence rule (likely .o/.a/.so wins over .bn, with
  `--prefer-source` to override) is open.
- bnc would also gather binary artifacts from `IMPL_PATH` and feed
  them to the linker automatically (today users supply via
  `--cflag`).
- See [`plan-package-search-paths.md`](plan-package-search-paths.md)
  § "Future: binary impl artifacts".

## REPL

### REPL: a constraint use of a pointer type argument does not wait for its impl, and impl keys ignore the receiver's shape — 🟡 IN PROGRESS (claimed 2026-12-07, work-7/session ff6d76c5, self-drive batch); was 🔴 OPEN (minor: a forward reference rejected at the prompt; found 2026-11-04, temp-5, review of the Self-is-the-receiver change; by reading, not probed in a REPL; pre-existing)

A type argument satisfies a constraint only through an impl whose receiver it is (gen.satisfy), so `impl *Box : Sizer`
serves `sz[*Box]` and not `sz[Box]`.  But reportConstraintMiss (pkg/binate/check/check_generic.bn) parks a use on an
impl not yet declared only when the type argument, alias and `readonly` peeled, is a named type: `sz[Box]` waits on
`Box:Sizer` (TestPendingCastAndConstraintWaitOnImpl), while `sz[*Box]` typed before `impl *Box : Sizer` is an error
at once.  And the keys name only the receiver's base type (implRecvKeyName, implBound): a parked `sz[Box]` is woken
by `impl *Box : Sizer` and then fails, and an `impl Box : Sizer` already made counts as binding a `*Box` use, so it
is reported rather than parked.  Fix: peel one raw or managed pointer level in reportConstraintMiss, as
noteMissingImpl does for conversions, and key a constraint use on its receiver shape (`*Box:Sizer`), so only an impl
with that receiver wakes it or counts as binding it; REPL tests for each.

### REPL: should an impl of one receiver shape replace a parked impl of the same interface in another? — 🔴 NEEDS DECISION (found 2026-12-07, work-7, review of the REPL constraint-shape change; pre-existing)

At the prompt a declaration replaces an older parked one sharing a direct key (dropSupersededPending,
check/check_pending.bn), and an impl's direct keys include `T:I` (T its receiver's base type), so a parked `impl Box :
Sizer` is dropped when `impl *Box : Sizer` is typed, though a package may declare both.  The constraint-shape change
first made only the `impl R : I` keys direct (both stay parked) and took that back out on its review:
- Replace (as now): with `impl Box : Sizer` and then `impl *Box : Sizer` typed before `func (b Box) Size() int`,
  only `impl *Box` resolves, and `sz[Box](bb)` is then "does not satisfy" (the review's run of a bni without the
  change).
- Keep both: an impl that can never check stays parked for the rest of the session (the REPL has no way to drop a
  parked declaration), and in a cycle it holds the others: with `impl Box : Sizer`, `impl *Box : Sizer` and `func (b
  *Box) Size() int { var s *Sizer = b; _ = s; return b.n }` -- the conversion waits on `Box:Sizer`, which both
  impls provide -- the three form one retry group, `impl Box` fails its coverage check, and all three stay parked,
  as does a later `var s2 *Sizer = &bb` (the review's run of a bni with the change).
Options: (a) replace, as now; (b) keep both, with a way out: a declaration waiting on a key two parked declarations
provide is grouped with whichever resolves, and/or a prompt command that drops a parked declaration; (c) keep both
and accept a session that sticks.

### `readonly T` does not satisfy T's constraint, though `readonly int` satisfies `int`'s — 🔴 NEEDS DECISION (found 2026-10-16, work-6, review of the Self-constraint proposal; reproduced; pre-existing)

Inside `func f[T lang.Orderable](t T)`, `g[readonly T](r)` (for `func g[U lang.Orderable]`) is rejected ("type
argument readonly T does not satisfy constraint Orderable"), while `g[readonly int](x)` is accepted: the
concrete-type arm of typeSatisfiesConstraint matches impls with Identical, which strips `readonly`, and the
type-parameter arm tests `t.Kind == TYP_TYPE_PARAM` without peeling it.  Decide whether `readonly T` satisfies T's
constraint (then that arm peels `readonly`, and a `Self` arm does the same), or whether `readonly int` stops
satisfying `int`'s.  The `Self` arm (binate `2aaeb6013`) peels no `readonly` either, and gen.satisfy's text (docs
`5ba93bd`) says only a parameterized impl can match a type built from type parameters or `Self`, which reads as
`readonly T` never satisfying: revise both with the decision.

### REPL — Tier-4 follow-ups + pretty-printer (all five tiers landed) — 🟡 OPEN (low priority)
Residual (all five REPL tiers landed):
- **Tier 4**: refcount-aware shadow warning (today fires unconditionally); forced-shadow escape hatch (syntax TBD per `claude-notes.md`).
- **Pretty-printer** (`pkg/replprint`) — deferred until interfaces land (`bootstrap.println` is a temporary hack; don't entrench it).
(Background/history archived in claude-todo-done.md.)

### REPL: continuable suspend/resume (Stage 6) — 🟡 OPEN (future)

Was Stage 6 of the now-archived [`done/plan-repl-embeddable.md`](done/plan-repl-embeddable.md)
(the rest of that plan landed; its API was superseded by the `Kernel` reshape,
design in [`done/plan-repl-kernel.md`](done/plan-repl-kernel.md)). **What**: pause a
running evaluation and resume it later — the VM frame stack is heap-resident so
pure-interpreted execution is suspendable in principle, but the active frame's
control state (`pc`, `funcIdx`, `regs`, `frameBase`) is host-stack-local in
`execLoop`, so the active frame needs a side-field to hold its resume pc.
**When**: only if a host needs pause/resume (e.g. a wasm worker yielding to the
event loop mid-eval); not needed for the current Kernel request/reply model.
Tracked here so archiving the plan doesn't strand it; belongs under the Kernel
design if picked up.

## ARM32 bare-metal / native arm32 backend

### native arm32 backend — P6 (VFP + hard-float) in progress; P0–P5 done

`pkg/binate/native/arm32` (IR→ELF32) is complete through P5: baremetal soft-float is
FULLY GREEN (`builder-comp_native_arm32_baremetal` 2851/0, only the legit
`982_c_global_environ` xfail — no libc `environ` on baremetal).  **Open:** P6 (VFP +
hard-float for `arm32-linux` native) — in progress — and P7 (promote baremetal to a
blocking modeset + full unit sweep).  Authoritative live tracker (phase status, landed
commits, deferred shapes): [plan-native-arm32.md](plan-native-arm32.md).  Backend
deferrals are all **fail-loud** (an unimplemented shape emits a clean COMPILE_ERROR,
never silent wrong-code).  Delivered P0–P5 history is in claude-todo-done.md.

### ARM32 bare-metal OS endgame — FUTURE (beyond QEMU)

The QEMU-baremetal conformance path is delivered (the native backend runs green under
`qemu-system-arm` semihosting).  The remaining ambition is real-hardware OS-dev — per-board
UART drivers, MMU, crt0/linker-script conventions, a bare-metal `bootstrap.bni` — sketched
in the DRAFT [plan-arm32-bare-metal.md](plan-arm32-bare-metal.md) (needs a review pass
before implementation).  Not scoped to the current milestone.

## stdx containers: Map/Set key-type ergonomics

**STATUS 2026-07-18 — the Fn-variant unblock path is DONE for the lint sites.**
The function-taking `containers/mapfn.MapFn[K any,V]` / `setfn.SetFn[T any]` (key on
ANY type via explicit hash+eq fns — NO `lang.Hashable`) is the first of the two
unblock ways below, and it is now adopted where it cleanly fits.  LANDED (lint
cluster, keyed on the owned `@[]char` via a shared `nameHash` djb2 + `nameEq` in
`pkg/binate/lint/namekey.bn`): `unused_local.Refs`→SetFn (`578f60a0`); the shared
`refIndex` `ValNames`→SetFn + `TypeNames`→counting `MapFn[@[]char,int]` (renamed
`TypeCounts` — unused-type needs the COUNT, not membership) (`954ad648`);
`unused_func` funcReach `Reach`→SetFn + `CNames`→`MapFn[@[]char,int]` (`0486c6c4`);
and `refIndex`'s per-file qualifier set as a composite-key `SetFn[qualKey{File,Name}]`
(`f6f89eab`).  DECLINED (verified + adversarially confirmed): the VM name-keyed
lookups — `func_index.bn` (already an O(1) hand-rolled djb2 map; converting is pure
code-churn), `lookupGlobalAddr`/`lookupDataSymAddr`/`findIfaceVtable`/`LookupExtern`/
`lookupVtableAddr`.  They take BORROWED `*[]readonly char` / string-literal keys
(incl. the public `LookupFunc(*[]readonly char)` API and interp's `"main.__entry"`),
which MapFn's uniform-OWNED-`K` interface can't serve without a per-lookup `@[]char`
copy; their insert-owned / lookup-borrowed asymmetry is the correct design.  The
INTRINSIC `hashmap.Map[K lang.Hashable]`/`set.Set` path (the two `###` sub-entries
below) stays design-open, but is a nicety — not needed for the adoption above.

Motivation for both entries below: the container-adoption audit (2026-07-09,
see the `Adopt stdx/containers Vec …` opportunistic entry) found that `Vec[T]`
is usable across the non-BUILDER tools *now*, but `hashmap.Map[K lang.Hashable,
V]` and `set.Set[T lang.Hashable]` are blocked at nearly every real site —
because those all key on an *identifier or path name* spelled `@[]char`, and
only scalar primitives implement `lang.Hashable`
(`impls/core/common/pkg/builtins/lang/order.bn`; no impl for `@[]char`/`[]char`,
any slice/pointer, or any struct). Blocked sites include vm's `func_index.bn`
(an ENTIRE hand-rolled djb2 open-addressing hashmap on the hot func-resolution
path — the smoking gun), vm `LookupExtern`/`lookupGlobalAddr`/`findIfaceVtable`,
lint `unused_func` reachability + `refs`/`unused_local` membership, interp/repl
path-dedup sets, and asm/parse's const symbol table. Two complementary ways to
unblock them:

### Derived/structural Hashable for aggregates (slices, arrays, structs of Hashables) — 🟡 DESIGN OPEN (2026-07-09)
- **Idea**: make an aggregate whose components are all `lang.Hashable` itself
  `lang.Hashable`, derived structurally: a slice `@[]T`/`[]T` and array `[N]T`
  with `T: Hashable` (Hash = fold over element hashes; Compare = element-wise /
  lexicographic), and a struct whose fields are all Hashable (Hash = combine
  field hashes; Compare = field-by-field). Since `char` is Hashable (via its
  `uint8` alias), this makes `@[]char` — *the* Binate string — Hashable, so
  identifier/path-name keys "just work" with no new type.
- **Why this over a dedicated string type** (the user's steer, 2026-07-09):
  adding a distinct `String` type to be the Hashable key conflicts with the
  widespread `@[]char`-as-string convention, including `std/strings` (which
  operates on `@[]char`/`*Builder`, not a string type). We'd end up with two
  string representations and conversion friction. Structural Hashable keeps
  `@[]char` as the string and just makes aggregates-of-Hashables usable as keys.
- **Open design questions**:
  - Automatic/blanket vs. opt-in: is this a built-in structural rule in the type
    system, or a conditional generic impl (`impl []T : Hashable where
    T:Hashable`)? Binate today has NO derived/blanket impls, and the
    `AllowUniverseRecv` gate restricts who may `impl` on universe
    primitives/slices — where would these impls live, and can the constraint
    system express the conditional form?
  - Hash fold + Compare semantics (which mixing function; is lexicographic the
    intended slice `Compare`?).
  - Scope: `@[]T` and `[]T`; arrays `[N]T`; structs. Pointers (`@T`/`*T`) should
    almost certainly NOT auto-derive (identity-vs-pointee hashing is a footgun) —
    leave them out.
  - Cost: `Hash`/`Compare` on `@[]char` is O(len) — fine for map keys.
- **Relatedly — should the comparison OPERATORS drive `.Compare`? (folded in 2026-07-11)** The
  question "should any `==`-capable type automatically have a `.Compare` (with `== iff Compare==0`),
  and any `<`-capable type a `.Compare` (with `< iff Compare<0`)?" is **the same call as this entry**,
  one layer down (`Compare`, not `Hash`). The **`<`-side is moot**: the only `<`-capable types are
  the numeric scalars, which `lang` already ships as `Orderable` with a `<`-consistent `Compare` — no
  non-scalar type has `<` (operator overloading is off the table). The **`==`-side is the live one**:
  `==`-capable *aggregates* (structs/arrays, §13.6 `expr.compare.aggregate`) have `==` but **no**
  `.Compare` today; making them auto-`Comparable` with `== iff Compare==0` **is exactly this
  structural derivation** (its derived-`Comparable`/`Compare` half). Key: the **consistency guarantee**
  (`== iff Compare==0`) is only achievable by the compiler *deriving* `Compare` from `==` — a
  hand-written `Comparable` impl on an `==`-capable struct can silently disagree with `==` (like
  `Orderable`'s unenforced total-order promise). **So decide `==`→auto-`Compare` HERE:** adopt
  structural derivation → `==`-capable aggregates are auto-`Comparable` (consistent by construction),
  `Hashable` following with a component-`Hashable` constraint; keep no-derived-impls → aggregates need
  explicit impls and operator↔`Compare` consistency is at most a documented, unenforced obligation.
  (`Equatable`/`Equals` was considered and **rejected** 2026-07-11 — keep just `Comparable`+`Orderable`;
  equality stays `Compare==0`. And operators are never available on generic type params — spec
  `expr.compare.typeparam`, §13.6.)
- **Payoff**: unblocks the entire compiler-domain Map/Set class in one move,
  including deleting vm's hand-rolled `func_index.bn` hashmap in favour of
  `hashmap.Map`. Supersedes the key half of the "168 `slices.Append` in loops"
  note elsewhere in this file — the same key-ergonomics gap.

## Opportunistic code cleanups

### Migrate `pkg/semihost`'s assembly to the package-`.s` mechanism — 🟢 candidate (2026-09-21)

pkg/semihost is a `.bni`-only package whose mangled definitions
(SemihostWriteChar/SemihostExit/SemihostGetCmdline) live in
runtime/baremetal_arm32/semihost.s, injected per-target via cmd/bnc's
targetRuntimeFiles — the pre-§16.10 arrangement the package-`.s` mechanism
was built to retire. Note the current mechanism requires an impl dir with
build-included `.bn` files (§16.10: a `.s`-only dir is not an impl dir), so
the migration needs either a stub `.bn` or relaxing that rule — surface the
design choice before doing it. crt0.s (startup glue, pre-package) and the
`__aeabi_*` set (unmangled helper surface) stay link-time runtime files.
abi/07 §7.4 documents the two-arrangement split (docs e5483a0); update it
if this lands.


### Use interfaces more (where an interface is the best/natural design)
- **Framing (2026-07-16)**: the bar is NOT "opportunistic / cheap
  cleanup".  The question is *what is the best/natural implementation*
  for a given piece of code — and where an interface is that, but we
  used a lesser pattern (often because interfaces landed late, not
  because they were unwanted), it should be converted *eventually*, with
  the honest caveat that the cost may be high.  Evaluate each candidate
  by payoff (quality / consistency / bug-resistance / clarity) balanced
  against conversion cost — not by whether it's a quick win.
- **Constraint**: interfaces are supported by the current BUILDER
  (`bnc-0.0.11`), so all of cmd/bnc's dep tree is fair game.  (Generics
  too now, but they're not needed for interface adoption.)  NOTE:
  interface values must be constructed from locals, not package globals
  — `&global` iface construction was a codegen bug (fixed; see
  conformance/495).
- **Candidate 1 — native arch emit (NEAR-TERM; natural interface).**
  `pkg/binate/native/{aarch64,x64,arm32}` each have a ~30-line
  `EmitObject` that is the *same algorithm* (FinalizeStrings → `asm.New`
  → text section → per-func `emitFunc` loop → shims/strings/globals/
  vtables/descriptor/SatEntry → `ResolveFixups` → `Finalize` → write)
  over per-arch primitives, plus byte-identical name helpers
  (`stringLabel`/`stringMSSym`/`globalSymFor`) and near-identical
  `emitStringTable`/`emitGlobals`.  The natural design is the skeleton
  written ONCE against a `common.ArchEmitter` interface (`wordBytes`,
  `emitFunc`, `resolveFixups`, `writeObject`, prefix set/clear, …) with
  three impls — a real "use interfaces more" instance, not ceremony.
  Tracked/executed under its own todo (see "De-duplicate the triplicated
  native EmitObject").
- **Candidate 2 — AST/IR tagged unions (LONG-TERM; genuinely
  debatable, HIGH cost).** `ast.Expr/Stmt/Decl/TypeExpr` + `ir.Instr`
  (~138 kinds) are one wide struct + `Kind`/`Op` tag, dispatched at
  ~2200 sites across ~228 files.  This is the *expression problem*:
  tagged-union+switch makes adding a PASS cheap and a KIND expensive;
  interfaces/visitors invert it.  A compiler adds passes far more often
  than kinds, so tagged-union+switch is a standard, defensible design
  here — but "defensible" isn't "obviously best", and the missing-case
  fragility is real (no exhaustiveness checking; an unhandled op silently
  emits `; unhandled op N`).  Do NOT dismiss it as settled; but its main
  safety payoff is far cheaper via exhaustiveness checking (see that
  todo) than a 228-file rewrite.  If ever converted, it's a deliberate,
  staged, multi-month project.
- **Candidate 3 — minor**: the `asm/{elf,macho}` object writers share a
  `Write(@asm.Assembler, path, …)` shape selected by a static branch;
  a small `Writer` interface is plausible but low-payoff.  The asm
  instruction encoders and the enum→value string maps (`OpName`,
  `*KindName`) are NOT interface targets (different operand types /
  pure enum→value where `switch` is correct — an interface there is one
  empty marker type per value).
- **Landed (2026-05-26): driver `Backend` interface** (binate
  `0ee0faa`, `bda81ca`, `6dacb23`): `cmd/bnc/compile.bn`'s `Backend`
  (`compileModule`, `llvmBackend`/`nativeBackend`) collapsed the
  duplicated driver flow; pkg/native got an internal arch `Backend`.
  These + `ReplSession` are the only compiler-internal interfaces so far
  — the point above is that this is under-use to correct where natural,
  not a sign interfaces don't fit.

### Consider raw-slice-literal sugar `*[]T{...}` (language feature)
- Today a raw slice over static data is spelled `[N]T{...}` + `arr[:]`
  (a named array local, then a slice view).  Sugar `*[]T{...}` would let
  a raw slice literal be written directly.
- **Open design question**: where does the backing array live and how
  long?  The literal must materialize a backing (a stack temp) whose
  lifetime covers every use of the resulting `*[]T` borrow — same
  lifetime concern as `arr[:]` today, but implicit.  Needs a concrete
  rule (e.g. backing has the enclosing statement's / block's lifetime)
  before it can be specced; get sign-off on semantics before any impl.
- Parser + typecheck + codegen work; not a mechanical change.  Was the
  second bullet of the (now retired) "clean up conformance tests to use
  array literal + `arr[:]`" cleanup — split out because it is a language
  feature, not a test cleanup.
