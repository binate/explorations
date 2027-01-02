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

### A package imported at the REPL after another failed on a generic instance both name is loaded without that error, or aborts the session: `import "pkg/ua"` (failing on `libg.G[lib2.T1022]`'s body), then `import "pkg/ub"`, which names it too — 🔴 OPEN (MAJOR: the REPL session aborts, or a package whose own instance is in error is loaded; found 2027-01-02, work-1, a review of the per-package depth marks; pre-existing: the released bnc-0.0.17's bni aborts the same)

Reproduce with `bni --repl` on an empty main file, `-I` / `-L` also naming a directory that holds:
- pkg/lib2.bni: `type T1022 struct { v int64 }` (and, for the depth form below, the chain `type T0 struct { n T1 }`
  ... `type T1021 struct { n T1022 }`, so T0 nests 1024 levels); its `.bn` only the package clause.
- pkg/libg.bni: `import "pkg/lib2"` and `func G[T any]() int { var a [sizeof(T) - 20]uint8; return len(a) }`.
- pkg/ua: `func A() int { return libg.G[lib2.T1022]() }`; pkg/ub: `func B() int { return libg.G[lib2.T1022]() }`
  (each importing lib2 and libg, each `.bni` declaring its function).

At the prompt, `import "pkg/ua"` reports `libg.bni:3:40: array length is too large (in G[T1022], instantiated at
ua.bn:4:29)` and does not import ua, as it should; then `import "pkg/ub"` aborts the session with `panic: internal
error: no checked copy of generic instance pkg/libg.G__bn_inst__1_N2_3_pkg4_lib25_T1022` (irgen/gen_generic_copy.bn).
`import "pkg/ub"` alone reports the error at ub's site and does not import ub; bnc, compiling a program that
imports both, reports one error naming both sites (`(in G[T1022], instantiated at ua.bn:4:29; in G[T1022],
instantiated at ub.bn:4:29)`) and fails, as it should.  The depth form -- G's body `var a [1]T`, instantiated at
lib2.T0 -- does not abort: `import "pkg/ua"` reports `type nests too deeply` in G[T0] at ua's site, and `import
"pkg/ub"` then prints `package pkg/ub loaded`.  bnc reports that error at ua's site only, and fails.

Cause (from reading the code, not traced through): the mid-session import fails a package only when its own check
adds errors (mid_session_import.bn: `len(CheckerErrors()) > pkgErrsBefore || importsFailedPkg(s, pkg)`), and ub's
check of the failed instance adds none -- contextualizeInstanceErrors names ub's site in the error ua's check
reported -- so ub is lowered, and IR-gen finds no checked copy of the failed instance.  In the depth form the
instance's own check passed (the report is made after it, when endFormedDepths measures the types formed), so the
instance's state is OK, needsInstanceCheck (check_instance_state.bn) does not check it again for ub, and ub's check
forms nothing; were it checked, formedDepthError would name ub's site in ua's error the same way.  The per-package
depth rule (user, 2027-01-02, "Per package (Recommended)": each package reports its own types nesting too deeply,
and the REPL fails libb) covers a package's own forms and reads, not an instance another package checked first.

Fix (to decide): the import gate fails a package that names an instance in error (the checker records the failed
instances each package names, or an error the sites it names), and a depth report among an instance's formed types
marks the instance failed, as an error in its check does, so a later package's check names it too.  Tests: an
expected-fail REPL case of both forms (pkg/binate/repl or an e2e script), and a check test that a second package's
check names the depth form's instance.

### A named-array local initialized by its composite literal is boxed as the unnamed array type: `var n N1 = N1{3, 4}`, then `&n` in a `*any` fails `.(*N1)` — 🔴 OPEN (MAJOR: wrong code, an assertion that must succeed fails; found 2027-01-01, work-7, a review of the self-drive batch's readonly change; pre-existing, bnc-0.0.17 too)

With `type N1 [2]int`, `var n N1 = N1{3, 4}` and `var x *any = &n`, `_, ok := x.(*N1)` gives ok false, on LLVM and
native aa64 (a bnc of binate main `c62cd4765` with the self-drive batch, which touches nothing here, and bnc-0.0.17
alike), as does `var k = N1{5, 6}` boxed as `&k`; a review saw the IR box them with the unnamed `[2]int`'s interface
table (`___nameless_a2_N0_3_int` in its name).  A zero-initialized `var n N1`, a local assigned later (`m = N1{3,
4}`), a `*N1` local holding `&n`, and a named struct initialized by its literal (`var p Pt = Pt{x: 1}`) all give
true.  Not traced: the boxed local's type seems to come from its initializer's literal, typed as the array rather
than N1.  Test, with the fix: that program as a conformance test, every mode, the named array initialized by its
literal and by an inferred `var k = N1{...}`.

### The compiler crashes on a variable declared as a generic struct's instance whose type argument reads the variable's own field: `type S[X any] struct { a X }`, `var G S[[len(G.a)]int8]` — 🟡 IN PROGRESS (claimed 2027-01-01, work-7/session ff6d76c5, self-drive batch 3; found designing the fix of "Is a type argument of a generic struct's instance read when a `len` operand selects a field that does not use it? ...", whose code it is), MAJOR (a compiler crash; a regression from binate `1f6ef8b4c`: bnc-0.0.17 reports "variable type cycle involving `G`")

A bnc built from main (`c62cd4765`), with changes on top that do not touch this code, dies of SIGSEGV on the
program (`func main` printing `len(G.a)`).  lldb shows 131 levels of collectFieldHeadReads, collectTypeExprReads
and collectExprReads, then the stack overflow: the by-name walk reads, for the `len` operand `G.a`, the type
arguments of the instance G is declared as in G's place (collectFieldHeadReads, check_by_name_index_reads.bn), and
`[len(G.a)]int8` there selects G's field again, with nothing to stop it.  Fix: the walk reads a declaration's type
arguments in place of the variable once, and stops when it comes back to them, leaving the cycle to the
resolution, which reports it; the head (declaredInstanceFieldHead) guards the same return.  Test: the program in
a `.bn` and a `.bni`, the cycle reported once; with `a [3]int8; b X` in S's place, valid (the entry above, (b)).

### The checker never checks a package variable's initializer -- an ill-typed program compiles -- when the variable is typed by a generic's composite literal whose own field reads it, and another variable's length reads that field: `var W = G[int8]{b: true}` — 🟡 IN PROGRESS (claimed 2027-01-02, temp-5; user: "Fix it first (Recommended)"); was 🔴 OPEN (MAJOR: an ill-typed program is accepted, and a valid one panics IR-gen; found 2027-01-01, temp-5, re-probing its claimed len-chain receiver entry's forms on binate `0dde2ea23`; pre-existing: binate `73fa54aa3` the same)

    type G[X any] struct {
        a [len(W.b)]X
        b [3]X
    }

    var W = G[int8]{b: true}
    var V [len(W.a)]int8

    func main() { testing.Println(len(V)) }

compiles and prints 3, though `true` cannot be assigned to `[3]int8`: the declared `var W G[int8] = G[int8]{b: true}`,
and a non-generic G, report "cannot assign untyped bool to [3]int8".  With `{b: Undef}`, or any variable as the
operand (`{b: Q}` with `var Q [3]int8`, or the valid `var Q [len(V)]int8`), the checker accepts the program and
IR-gen panics: "internal error: the checker kept no record of Undef for IR-gen (compiler bug)".  Without V the
program is "cyclic type definition involving `G`" (a false cycle, listed in temp-5's claimed entry "A method called
in a length on a variable's `len` chain is still a false cycle ...", whose `var W = G[int8]{b: Q}` panic is this
bug).  W's initializer is never checked, or its check's reports and records are dropped.  Root cause not traced; a
guess to check first: W is defined on demand from its head type (G[int8]) while G[int8]'s layout is being built, its
initializer is checked in a layout frame that waits, so its reports are dropped and its records undone with the
frame's, and W is kept as checked.  Fix: find where the check is lost, and check again a variable whose initializer's
check was undone.  Tests: the forms above in every declaration order, as check unit tests, and a conformance test of
the ill-typed form expecting its error.  Probes: the session scratchpad's b14/p407 (e1 .. e16; not durable).

### Is `readonly RI` the type `RI` when `type RI readonly int8`?  A `.bni`'s `var W RI` against its `.bn`'s `var W readonly RI = 3` is now rejected — 🟡 IN PROGRESS (claimed 2027-01-01, work-7/session ff6d76c5, self-drive batch 3; user: "yes, take them as a self-drive"), decided 2026-12-31: one type (found 2026-12-31, work-7, the second review of self-drive batch 2)

Spec type.readonly.named makes a named type over a readonly type read-only at its own level, "as an alias of one
is", and says nothing of identity; the checker keeps `readonly RI` and `RI` apart everywhere on main: `*readonly RI`
does not assign to `*RI`, `Box[readonly RI]` and `Box[RI]` are two instances, and a `.bni`'s `func F() *readonly RI`
does not match a `.bn`'s `func F() *RI`.  For an alias (`type RO = readonly int8`) `readonly RO` is RO, as
MakeReadonlyType makes `readonly readonly int8` one readonly (IdenticalStrict, since binate `c422180f4`, "compare a
.bni variable's type with its .bn's, readonly too").  That change compares a `.bni` variable's type with its `.bn`'s
by IdenticalStrict, as spec pkg.bni.consistency asks ("including any `readonly` modifier"), so `var W RI` against
`var W readonly RI = 3`, and `var P *readonly RI` against `var P *RI = &x`, which main accepted before that change
(it compared with every readonly peeled), are rejected.  Decision: keep the two types apart (close this: the `.bni`
writes what the `.bn` does), or make a readonly over a named type readonly at its level that named type, as for an
alias -- in identity everywhere (assignability, instances, the `.bni` match), not in the `.bni` match alone.

Decided 2026-12-31 (user: "1: (b)"): a readonly over a named type read-only at its own level is that named type, as
for an alias, in identity everywhere: `*readonly RI` assigns to `*RI`, `Box[readonly RI]` is `Box[RI]`, and the
entry's `.bni` forms match their `.bn`s.  To do: say so in type.readonly.named (regenerating rule-ids.txt), then the
checker, with tests of each place.

### A raw-slice composite literal of a named type read-only at its level is rejected: `*[]RI{3, 4}` with `type RI readonly int8` — 🔴 OPEN (a valid program rejected; found 2027-01-01, work-7, a review of the self-drive batch's readonly change; pre-existing)

With `type RI readonly int8`, `var a *[]RI = *[]RI{3, 4}` reports "raw-slice composite literal requires const
elements; use *[]readonly T{...} or @[]T{...}" (a bnc of binate main `c62cd4765` with the self-drive batch), where
the alias form `*[]RO{5, 6}` (`type RO = readonly int8`) and `*[]readonly RI{1, 2}` compile: RI's elements are
read-only as RO's are (type.readonly.named).  checkCompositeLit (check_expr_composite.bn) asks ElemHasConst
(type_helpers.bn) of the element type, which peels aliases and readonly wrappers and stops at a named type.  Fix:
ask whether the element type is read-only at its level (`IsReadonly()`) -- ElemHasConst has seven other callers, so
change it only after checking each; test `*[]RI{...}` valid, compiled and run.

### An opaque export's hidden `readonly` decides its importers' type identity: `*readonly q.RI` is `*q.RI` only when q's `.bn` defines `type RI readonly int8` — 🔴 NEEDS DECISION (found 2027-01-01, work-7, a review of the self-drive batch's change making a readonly over a type read-only at its level that type)

With q's `.bni` forward-declaring `type RI` (opaque to importers) and `func Ptr() *readonly RI`, and q's `.bn`
defining `type RI readonly int8`, an importer's `var p *q.RI = q.Ptr()` and `var by q.Box[*q.RI] = bx` (bx a
`q.Box[*readonly q.RI]`) compile and run with a bnc of the batch; with q's `.bn` defining `type RI int8` instead,
the `.bni` unchanged, both are "cannot assign".  So the importer's check depends on q's hidden `.bn`, not only on
its `.bni` (separate compilation).  An opaque export is one type object, filled from the `.bn`, its importers kept
from its fields and by-value uses through OpaqueExportPkg (types.bni), and IsReadonly looks through its underlying
type from any package, so FoldReadonly folds it there too -- in identity, instances and mangled names.  bnc-0.0.17
rejects both forms (it kept `readonly RI` and RI apart everywhere).

Options: (a) a readonly over an opaque export never folds, in its own package too: identity depends on the `.bni`
alone and is the same in every package, while inside q `readonly RI` and RI are two types though RI's locations stay
read-only; (b) fold inside q, not in importers: each check depends only on what it sees, but `Box[*readonly RI]` is
then one instance in q and two in an importer, whose mangled names and type identities differ across the package
boundary; (c) reject a `.bn` definition that makes a forward-declared type read-only at its level (a read-only type
is declared in full in the `.bni`); (d) fold everywhere, as now.  Recommendation: (a) -- (c) also settles it, at the
cost of read-only opaque types.

### A typed float32 constant expression is read at float64: `const tx float32 = 0.1 * 3.0` makes `tx == 0.3` false — 🟡 IN PROGRESS (claimed 2026-12-10, work-6: the float constant change folds a typed float32 constant at float32, and its CONST_EXPR re-lowering goes); was 🔴 OPEN MAJOR (silent wrong code; found 2026-12-10, work-3, a review of the float32 switch case fix; pre-existing: IR-gen's constant-expression reads, which that fix does not touch)

`const tx float32 = 0.1 * 3.0` is kept as a constant expression (CONST_EXPR) and lowered again at each read
(genConstExpr / genDeclaredConstExpr, irgen/gen_const_expr.bn) as untyped float64 operations (`fmul double`); the
constant's declared type is never applied.  So with `const ty float32 = 0.3`, `tx == 0.3` and `cast(float64, tx) ==
cast(float64, ty)` print false on LLVM and native aa64 (a bnc of binate main `e17fb7a1d` plus the switch fix), and
`switch tx { case 0.3: ... }` takes the default.  With tx as a tag and a float32 variable v as its case, the compare
is `fcmp oeq double %tag, float %v`, which clang rejects, and native aa64 takes the default though `tx == v` is
true (`==` reconciles both operands' widths; a switch narrows only its case).  `var a float32 = tx` is right (the
store narrows it).  Fix: give an expression constant's read its declared type (a conversion to the constant's Typ
where emitModuleConstAt, gen_expr.bn, and the package-qualified read in gen_selector.bn lower a CONST_EXPR), or
fold it: work-6's in-progress decision (b) on "A float constant past its type's largest finite value" folds float
constant arithmetic in constval, which may settle this -- check with that work before starting.  Test:
conformance regressions/const-expr/float32-typed (binate `f775d7d3a`): those three reads, and the same constant
declared in an imported package's `.bni`.  It is expected to fail in every mode (`.xfail.all`), which normal
runs skip, so the fix must drop the marker.

### A typed floating-point constant expression written inline is lowered as operations at run time: its NaNs differ from the same expression's as a named constant — 🟡 IN PROGRESS (claimed 2027-01-02, work-6, in the float constant change); DECIDED 2027-01-02 (user: "NaN bits unspecified (Recommended)": option (b), the spec leaves the sign and payload of a NaN an operator or a float32 / float64 cast makes unspecified, for a constant as at run time; bnc keeps the canonical NaN for a named constant; re-measured that day with the change on main: the three inline results below on LLVM, native aa64, native x64 and the VM); was 🔴 NEEDS DECISION (found 2026-12-11, work-6, a review of the float constant change, which has not landed)

The float constant change (decided 2026-12-10, "(a)") gives a typed floating-point constant the canonical NaN where an
operator or a `float32` / `float64` cast makes a NaN (spec const.float.typed, as drafted for it).  IR-gen reads the
checker's value only for a named constant (and an integer switch case); an inline constant expression is lowered as
operations at run time, where the hardware's NaN rules apply.  With `Q = bit_cast(float64, cast(uint64,
0xFFF4000000000123))`, `bit_cast(uint32, cast(float32, Q))` is 0xFFE00000 inline (sign and the payload's top bits
kept, quieted) and 0x7FC00000 as a named constant; `S + 1.0`, S a signaling NaN, keeps S's payload inline; and
`cast(float64, 0.0) / 0.0` inline is 0xFFF8000000000000 on native x64 (x86's default NaN is negative).  Integer
constants cannot show this: an operator on typed integer constants is evaluated exactly as at run time
(const.expr.typed).  Options:
- (a) IR-gen emits the checker's value for every constant expression of a floating-point type (the checker records
  one per expression, or IR-gen folds them with constval), so a constant follows const.float.typed wherever written.
- (b) The spec leaves the sign and payload of a NaN that an operator or a `float32` / `float64` cast makes
  unspecified, for a constant as at run time (IEEE 754 leaves NaN propagation open too); bnc gives a constant the
  canonical NaN, and an inline expression may give the target's.  A NaN's exact bits stay available through
  `bit_cast`, which keeps them.
Recommendation: (b).  A constant's operator then means what it does at run time, as for integers, which is what
the rules for typed constants aimed at; (a) makes every inline constant expression a compile-time value (a larger
IR-gen change) while the same operator on variables stays target-dependent.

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

### spec: a string literal on the line after one continues it, which the spec does not say — 🔴 NEEDS DECISION (found 2026-12-07, temp-4, the bnfmt `;` fix; split from that entry, now done)

The parser joins a string literal to one on the next line, dropping the semicolon §5.13 inserts at the newline
(parse_primary.bn; an explicit `;` still ends the statement), and the tree's code relies on it (every multi-line
string run in a test).  The spec says neither: its grammar has `string_literal { string_literal }` (PrimaryExpr), and
§5.13 inserts a semicolon after a string literal at a newline, with no exception for a string literal on the next
line.  Options: (a) state the parser's rule in §5.13 -- no semicolon at a newline between two string literals -- with
a rule ID and conformance tests; (b) make the parser follow §5.13 as written, and the tree's string runs over lines
with it.  Recommendation: (a), the rule the tree is written to.  bnfmt keeps the `;` either way (binate `c9aabee8e`).

### A generic whose result cycles back through a generic over a type parameter that generic's constraint does not take reports "undefined: <method>" alone — ⏸ BACK-BURNERED (2026-12-15, work-3, self-drive batch 5: traced, the fix needs new state and a decision, see the last paragraph); was 🔴 OPEN (minor: an invalid program reported with a misleading error, its constraint failure and its cycle unreported; found 2026-12-11 by a review of work-6's self-drive batch 3; pre-existing: "undefined: Items" alone with a bnc built before batch 3's `len` head commits)

With `interface Arr { Items() [3]int }`, A implementing it and `func zero[U any]() U`, `func G1[U Arr]()
[len(zero[U]().Items()) + len(G0[U]())]int8 { var r [3]int8; return r }` declared before `func G0[T any]()
[len(G1[T]())]int8 { var r [3]int8; return r }` is "undefined: Items (in G1[T], instantiated at <G0's `G1[T]`>)"
alone, at G1's `Items`.  The program has two errors: T does not satisfy Arr at G0's `G1[T]`, and the result types
read each other (spec func.result.acyclic).  With G0 declared first, bnc reports both ("result type cycle involving
`G0` (in G0[U], ...)" and "type argument T does not satisfy constraint Arr"); with `T Arr5` (`Items() [5]int`),
where both calls fail their constraints, it reports the cycle and one of the two in either order.  The `.bni` form,
read by an importer, is "undefined: Items (in G1[T], ...)" and the constraint error, the cycle unreported.  Not
traced: G1[T] is likely resolved for T, whose own constraint has no Items, before the call is judged against G1's
constraints.  Fix: find where; tests: both orders, in a `.bn` and in a `.bni`.
Traced (2026-12-15, work-3, main ff77ad0a0, with G1 first): defining G1's signature checks an operand of its length in
full, which defines G0 on demand (batchFuncOnDemand); G0's result `[len(G1[T]())]int8` reaches definingInstanceResult
for G1[T].  Its probe with G1's type parameters standing for themselves needs U's constraint, the argument is G0's own
T, and G1's signature is being defined, so headlessOverParams gives the call a head and the result is resolved bound
to T (resolveResultBound), where `zero[T]().Items()` is "undefined: Items (in G1[T], ...)" -- before anything judges T
against Arr; the head is then the error type, and neither the constraint nor the cycle is reported.  The `.bni` takes
the same path (bniInstanceResult, bniHeadlessOverParams) and reports the constraint too.  Fix direction: judge
abstract arguments against the generic's constraints before resolving its result for them, and on a miss give the
head the error type, nothing reported, the operand's full check reporting the constraint.  The generic's type
parameters, their constraints resolved, exist while its signature is defined (installTypeParamScope in
resolveFuncDeclType) but nothing reaches them from definingInstanceResult: record them with Batch.FuncsDefining (and
the `.bni`'s FuncsDefining).  Open question for the fix: whether this order should report the cycle too, as G0 first
does -- G1's result needs G0[U]'s, which needs G1[T]'s, whatever T is -- which needs to know that G1's result, not a
parameter, is being defined (`func G1[U Arr](x [len(G0[U]())]int) [3]int8` is no cycle); FuncsDefining does not say.
Probes: the session scratchpad's a5/e226 (not durable).

### A result type cycle through a type argument's own method is missed: the program compiles, or bnc panics when the lengths have no fixed point — ⏸ BACK-BURNERED (2026-12-14, work-3, self-drive batch 5: traced as far as the last paragraph, the fix not yet found); was 🔴 OPEN (minor: an invalid program accepted, and a crash; found 2026-12-11 by a review of work-6's self-drive batch 3; pre-existing: main at 9abda284c does the same)

With `interface Arr { Items() [3]int }`, `func zero[U any]() U`, A implementing Arr, `const K = len(G1[A]())`, `func
G1[U Arr]() [len(zero[U]().Items())]int8` and `func (a A) Items() [len(G1[A]())]int`, G1[A]'s result type needs A's
Items's, which needs G1[A]'s (spec func.result.acyclic), yet the program compiles and prints 3, in a `.bn` and in a
`.bni` read by an importer; so does a cycle through two instances (A's Items reading `G1[B]`, B's reading `G1[A]`).
With A's Items's length `len(G1[A]()) + 1`, or G1's `len(zero[U]().Items()) + 1`, which no lengths satisfy, bnc
panics: "internal error: a len operand's type differs from its head's".  Declared in the other order (Items, then
G1, then K), a `.bn` reports "undefined: Items (in G1[A], ...)" and a `.bni` is accepted.  bnc-0.0.17 reported
"undefined: Items" and "type A does not implement Arr (method `Items` has wrong signature)".  Likely cause (not
traced): G1[A]'s result, resolved for A, calls A's Items through the constraint (findMethod), and Items's signature,
reading G1[A] again, is not taken for a re-entry of the result being resolved.  Fix: report "result type cycle" for
each form; tests: both orders, the two `+ 1` forms and the two-instance form, in a `.bn` and a `.bni`.
Traced (2026-12-14, work-3, main `c23f8164d`; the first form compiles and prints 3, the declared-later form reports
"undefined: Items (in G1[A], ...)"): none of the results-alone machinery runs (enterResultAlone, definingInstanceResult
and undefinedInstanceChain are never called).  On the by-name walk G1 is defined first (collectFuncDecl), then A's
Items (collectMethodDecl, defineBatchMethod), whose result's `len(G1[A]())` head (initHeadType) instantiates G1[A]'s
signature (resolveFuncInstanceSig) while Items is being defined; findMethod finds Items on A already
(batchMethodOnDemand is never called), so G1[A]'s length reads whatever Items' signature holds mid-definition, and
no re-entry is seen; K then reads G1[A] kept.  The three constraintCallMethod calls all come later, from the bodies'
`var r` lengths and the instance check.  Next: find what LookupMethod returns for a method whose signature is being
defined (and what length its result has then), and report the result type cycle where an instance's signature reads
it.  The `+ 1` panic did not reproduce with bodies declaring `var r` of the result's type: that form is "type A does
not implement Arr (method `Items` has wrong signature)" and "cannot assign [5]int to [4]int".  Probes: the session
scratchpad's a5/e313 (f1 .. f3; not durable).

### Is a composite literal of a type parameter (`T{}`) an error at the generic's declaration? — 🟢 DECIDED 2026-12-22: (a), see the last paragraph (user: "(a) sounds fine"); was ⚪ NEEDS DECISION (raised 2026-12-18, work-3, self-drive batch 8)

`func mk[T any]() T { return T{} }` compiles, and its instances run when the type argument is a struct, array or
slice (`mk[[3]int]()`; `T{v}` with `mk2[S](5)` or `mk2[@[]int](6)`).  An instance with any other type argument
(`mk[int]()`) reached IR-gen, which panicked: "IR-gen met a composite literal of a kind it does not build".  With the
fix for composite literals of other kinds (the entry below), the check of the instance's body, with T bound, rejects
it there: "invalid composite literal type int (...) (in mk[int], instantiated at ...)" -- option (b) below, with a
`TODO` in check_expr_composite.bn until this is decided.  Spec expr.composite says a composite literal builds a
struct, array, slice or string type, and gen.mono.check does not list a composite literal among the dependent
constructs, so as written `T{}` is an error at the declaration.  Options:
- (a) An error at the declaration, as the spec reads.  Nothing in the tree, the stdlib, examples, conformance, e2e
  or perf relies on it (a review's sweep, 2026-12-18); one checker unit test helper writes `type GL[E any]
  [len(E{})]uint8`, which would report the error too.
- (b) Dependent (gen.mono.check): judged per instance with T bound, so `mk[int]()` is an error at its
  instantiation and `mk[[3]int]()` stays valid -- what the fix does.  A spec change: list it in gen.mono.check.
Also: expr.composite's "or string type" names no type Binate has (string literals are `@[]readonly char`, a slice);
the rejection's message names struct, array and slice.  Whether the spec's wording changes is part of this.

Decided (2026-12-22; user: "(a) sounds fine"): (a), an error at the declaration, as expr.composite reads: a constraint
promises methods, not a literal, and `var t T` gives any T's zero value (decl.var.zero-init).  To do: reject a composite
literal of a type parameter at the generic's declaration (the TODO in check_expr_composite.bn), rewrite the checker test
helper that writes `type GL[E any] [len(E{})]uint8` (check_by_name_instance_order_test.bn), and drop expr.composite's
"or string type".

### A variable holding a function's instance as a value, read by that function's constraint, is a false variable type cycle — ⏸ BACK-BURNERED (2026-12-18, work-3, self-drive batch 8: cause traced, see the last paragraph); was 🔴 OPEN (minor: a valid program rejected; found 2026-12-18 by a review of work-3's gen.satisfy.order change; pre-existing)

`func G1[U I[[len(F())]int]]() [3]int8` with `var F = G1[A]` is "variable type cycle involving `F`", in either order.
F's type is G1[A]'s signature, which needs no constraint check (gen.satisfy.order), so the program is valid; `var X =
G1[A]()` with `I[[len(X)]int]`, `const K = len(G1[A]())` and `var V [len(G1[A]())]int8` all compile.  Fix: to trace --
likely the variable's type is taken from the instance's whole instantiation, constraint check included.  Probes: the
review's rv248/h9.bn, h5.bn.

Traced 2026-12-18 (work-3, lldb on a bnc from main at binate `3090166f2`): checkMain -> recheckDeferredVars ->
checkVarDecl(F) -> checkExpr(`G1[A]`) -> instantiateGenericFunc -> instanceConstraint -> resolving `I[[len(F())]int]`
-> evalArrayLen -> F, still its placeholder -> notePoisonedLen -> placeholderPoisoned -> errVarTypeCycle.  So F's type
is taken from its initializer checked in full, constraint check included, while F is typed.  A fix: resolve a
function instance's constraint speculatively (reports held) when it is formed while a variable is typed, and when the
resolution read a placeholder (placeholderSince), throw it away and check the constraint once the variables are typed
(as deferFuncConstraintCheck defers a resolved one, but deferring the resolution too).  What makes it more than a
guard: a placeholder read is not undone by dropping its report -- placeholderPoisoned appends to the batch's
PoisonedBy and the resolution leaves instances over an error length (`I[[<error>]int]`) in the caches -- so the
speculative attempt needs those rolled back, or the placeholder read detected before the resolution (the constraint's
reads of variables being typed, a walk like lenVarHead's).

Its fix must test resolveFuncConstraint's placeholder guard (`!placeholderSince(c, pm)`; the coverage review of binate
`bd1d661c6`, user: "Keep, note it (Recommended)"): today nothing needs it, as a constraint resolution that reads a
placeholder reports the variable's (false) cycle, but once the resolution is thrown away instead, a constraint
resolved over a placeholder must not be kept on the instance (keepFuncConstraints) for a later site.  A test:
`var V = h(f[U1, U1]())[0]` with `func f[T any, C Any2[[len(V)]uint8]]() [2]int8`, `func h(x [2]int8) [1][2]int8` and
`impl U1 : Any2[[0]uint8]`, and main naming `f[U1, U1]` again: U1's miss of Any2[[2]uint8] is to be reported at main's
site, which should fail without the guard -- check it (work-3's scratchpad, b11/ph/p10.bn; p11.bn the valid form).

### What a call through a type parameter means in a concrete instance's signature or fields: the type argument's own method, or the generic's constraint's? Types and functions answer differently — 🟢 DECIDED 2026-12-23: (a), see the last paragraph (user: "Go with your recs"); was 🔴 NEEDS DECISION (found 2026-12-18 by a review of the gen.satisfy.order spec text, work-3; pre-existing)

A generic's signature or field may call a method through a type parameter at a `len` head (spec gen.mono.constraint-call):
`func G[T I[[3]int]]() [len(make(T).Get())]int8` with `interface I[X any] { Get() X }`.  In a concrete instance
(`G[A]`) the call is either (a) **substitution**: the generic's text with A put in (gen.instantiate.type), so `make(A).Get()`
is A's own method and no constraint is read; or (b) **decided once**: the call's type is what the generic's declaration
gives it, from the constraint (gen.mono.constraint-call "type-checked against the constraint ... at body-check time",
gen.mono.check "decides every other rule once").  bnc follows (a) for generic types and (b) for generic functions, and
the two disagree on real programs: two type parameters each constrained by `H[other]{}.a`, H's field calling through
its T, is rejected as a cycle for a generic type (the review's p10: "V does not satisfy I[[3]int]") and accepted for a
generic function (p26); `func G[U I[[len(G[A]())]int]]() [len(make(U).Get())]int8` (p6) is valid under (a), a cycle
under (b) -- bnc accepts it (it crashed before binate's gen.satisfy.order change).  gen.satisfy.order is worded so as
to hold in both.  Decision: which model the spec states; then make types and functions agree, a test of each probe.
Probes: the review's r309/p6, p7, p10, p10b, p13, p13b, p26, p26b (work-3's scratchpad).

Decided (2026-12-23; user: "Go with your recs"): (a) substitution, for every kind of generic: a function instance's
signature is the generic's with each type parameter replaced by its type argument, as gen.instantiate.type and
gen.instantiate.alias make a type's and an alias's instance.  Rechecked before the decision (2026-12-22, a bnc built
from binate main at ea6f0680c): with a concrete type argument both kinds already substitute (p6 and p7 compile and print
3; p13 prints 3; p13b is "cannot assign [3]int to [4]int"), so the first paragraph's "(b) for generic functions" holds
only for an instance written, inside a generic's constraint, with a type parameter as its type argument: a type's
substitutes (p10 rejected, its cycle reported as "type argument V does not satisfy constraint I[[3]int]"), a function's
takes the result its generic's declaration gives, from that generic's own constraint (p26 accepted, printing 1; p26b,
with `+ 1` in W's constraint, rejected at F and at `F[A, A]`, so the constraint is read).  For a valid program the two
give the same types (iface.impl.coverage: an impl's method types are identical to the interface's); they differ only in
which programs are errors, each a constraint reaching back to itself through a `len` head.  To do: the spec text
(§12.2, a function instance by substitution); a function's instance over a type parameter substitutes, so p26 is an
error as p10 is; p10's and p26's cycle reported as a cycle, not "does not satisfy"; a test of each probe.

### A pointer to an alias of a generic type's instance is a false cycle — ⏸ BACK-BURNERED (2026-12-11, work-3, self-drive batch 5: cause traced, the fix extends instance postponement, see the last paragraph); was 🔴 OPEN (minor: a valid program rejected; found 2026-12-08, temp-5, the review of the `sizeof(*E)` rejection; pre-existing)

`type GB[E any] [K]int8`, `type T9 = GB[int]` and `const K = 16 + sizeof(*T9)` is "invalid recursive type alias
T9".  T9 is the instance GB[int], a defined type, which writes no array within `*T9`: `sizeof(*GB[int])` in its
place compiles (K is 16 plus a pointer's size), as do `type N [K]int8` with `sizeof(*N)` and with `type T8 = N`,
`sizeof(*T8)`.  A `len` head reaches it as well: with `type G[E any] [sizeof(*E)]uint8`, `const K = 16 +
len(G[T9]{})` is the same false cycle once the `sizeof(*E)` rejection resolves G's formed type argument in full
(accepted before it; `len(G[GB[int]]{})` is accepted).  The cause is not traced.  Fix: resolve the alias without
laying out the instance it names, as a pointer to the instance written in place does.  Test: conformance
spec/09-declarations-and-scope/253_sizeof_ptr_to_alias_of_instance, expected to fail.

Looked at 2026-12-10 (work-1, a self-drive batch; claim released, not traced): still the same with a
bnc built from that batch (both forms of spec test 253, "invalid recursive type alias T9" and "...
T10").  The only site that reports it is resolvePendingAliasNamed (check_pending_alias.bn), finding
T9 ALIAS_RESOLVING.  K's walk resolves T9 ahead as an alias (stepAlias, check_by_name_alias.bn),
whose call collects its target's reads -- GB's length reads K, which K's own walk is resolving --
while `*GB[int]` written in place has no such call; how T9 is still resolving when named again was
not traced, and needs an instrumented build.

Looked at again 2026-12-11 (work-1, a self-drive batch; claim released, not fixed).  Probes with a bnc built
from binate main fc34c015b plus that batch's checker changes: `type T9 = GB[int]` with `sizeof(*T9)` fails
declared before or after K, and so do `sizeof(@[]T9)` and `type T9 = *GB[int]` with `sizeof(T9)` -- an alias of
the pointer itself -- while `sizeof(*GB[int])` in K and `type T9 GB[int]` (a defined type) with `sizeof(*T9)`
give 24.  So it is the alias's resolution, not the pointer around its use.  Keeping the by-name walk from reading
a pending alias ahead when it is behind a pointer, a slice or a function value (collectTypeExprReads not adding
readAlias there) changed none of these: T9 is reached again while resolving when it is resolved where K is
evaluated too.  Next step: an instrumented build to see what resolves T9 a second time -- a guess is the layout
wait's undo-and-redo of a resolution reading K, which K being resolved makes.

Traced 2026-12-11 (work-3, with lldb: a breakpoint on errRecursiveAlias, in a bnc built from main that day): not
a second resolution, the first one's own nesting.  collectBatchTypeDecl -> resolvePendingAliasNamed(T9) -> stepAlias
-> finishAlias -> collectTypeDecl(T9), whose alias branch binds T9 only after `resolveTypeExpr(d.TypeRef)` returns;
that resolution builds GB[int] in place (resolveTypeInstantiation -> buildNewInstance: a concrete instance is never
postponed, postponeHere), the build's abstract declaration evaluates `[K]int8` (evalArrayLen -> constval -> K on
demand, batchConstOnDemand), and K's `16 + sizeof(*T9)` resolves the type `*T9`, whose name T9 is still
ALIAS_RESOLVING.  `sizeof(*GB[int])` written in place works because the instance cache hands back GB[int]'s shell,
registered before its build.  So T9's identity is known (GB[int]'s shell) long before it is bound.  Two designs:
(1) bind an alias whose target is an instantiation to the shell as soon as it is registered (before
buildNewInstance), reusing that alias type when collectTypeDecl binds it -- narrow, and it leaves `type T9 =
*GB[int]` (an alias of the pointer) failing; (2) resolve an alias's target identity first: postpone, at the target's
own level (not inside an array length or a type argument, which enterByValue already clears), the builds of the
concrete instances it names, as abstract instances behind a pointer are (postponeInstance), bind the alias, then
build them.  Building them right after binding gives the second form (K2, T10) a false constant cycle -- K2's walk
resolves T10 ahead, and GB2[int]'s build needs K2 -- so they would have to be built when the batch's collection is
done, or on use (then an instance only an alias names, never used, would not be checked: a missed error).  That
extends postponement to concrete instances, with the open gaps "Postponed abstract instances: three small gaps" (a
REPL rollback that keeps a build) in its way -- not a self-contained fix.

### A chain of named array types of an anonymous struct whose field lengths each select a field on an element of the next link's variable crashes the checker: `type B<i> [1]struct { b [len(G<i+1>[0].b)]int8 }`, `var G<i> B<i>` — 🔴 OPEN (minor: a crash on a deep program; found 2026-12-30, work-7, testing the fix of "A chain of struct types whose field lengths each select a field on an element of the next link's variable crashes the checker"; pre-existing: main before binate `4905d0b15` crashed on every element-selection chain)

At 6,000 links (then `var G<n> [1]struct { b [3]int8 }` and `const KZ = len(G0[0].b)`), check's unit-test binary
overflows its stack (SIGSEGV), in a `.bn` and a `.bni`; at 20 links the program is accepted.  With that fix the
neighbouring forms are resolved with no recursion (TestDeepChainThroughElementSelection): an element of an array of a
named struct, of a named array type of a named struct (`type B<i> [1]S<i>`), a raw pointer's pointee and a
dereferenced element.  The walk finds the selected field's type by the declarations (selectedTypeExpr,
elemTypeExpr), but reads a field's base ahead through the named type declaring the field (addFieldBaseReadsAs: its
`td`), and an anonymous struct has none, so nothing is read ahead of B<i>'s element.  Fix: unknown -- perhaps read
ahead the named type whose declaration holds the anonymous struct (B<i>), as a variable's own type is read.  Test:
the form as another shape of TestDeepChainThroughElementSelection.

### `len` of a field selected on an indexed variable's element needs the variable's whole type, as the spec reads: `type T struct { a [sizeof(X)]uint8; f [3]int8 }`, `type X struct { b [K]uint8 }`, `var W [1]T`, `const K = 16 + len(W[0].f)` is a cycle — 🟡 IN PROGRESS (claimed 2027-01-02, work-7/session ff6d76c5, self-drive batch 3; user: "yes, take them as a self-drive"; the decided core: `W[0].f`, `W[i].f`, `W.s[0].f`), decided 2026-12-31: (b); its scope 🔴 NEEDS DECISION (found 2026-12-29, work-7/session ff6d76c5, probing the self-drive batch, and filed as a false cycle; a review of the batch, 2026-12-30, read the spec against it)

The program is "cyclic type definition involving `T`" at K, with main's bnc (`5fabaf63c`) and bnc-0.0.17, as is `var
V [len(W[0].f)]int8` with `const K = 16 + len(V)`; with a variable of the element type -- `var G T`, `const K = 16 +
len(G.f)` -- it compiles (K is 19).  Spec decl.var.type-acyclic, by which decl.const.acyclic reads `len(e)`, lets a
field selected on a package variable, directly or on a field selected so (`W.b`, `W.s.b`), need of the variable's
type only the declarations the field is found through and the field's own type.  `W[0].f` is selected on an index of
the variable, which the rule does not name, so `len(W[0].f)` names W and needs its type, `[1]T`, whole: T's a, so
X's layout, so K -- a cycle as the spec reads, and the error is right.  check_member_unbuilt.bn's header reads it so
too (a field selected on an element "needs its whole type").  Options: (a) keep the rule -- nothing to fix but,
perhaps, a conformance `.error` test pinning the cycle; (b) extend the rule to an element of an array the variable
is, or a field selected so holds, at any index (`W[0].f`, `W[i].f`, `W.s[0].f`), the array needing only its element
type's declaration, as a named type selected on the way does -- a spec change, then the checker's selector reads to
follow it (the by-name walk has read the fields selected on an element ahead since binate `4905d0b15`, and the
program is still the cycle).  A conformance test written for (b) (K 19) was taken out of the batch.

Decided 2026-12-31 (user: "2: (b)"): (b), a spec change to decl.var.type-acyclic, then the checker's selector reads.
Its scope is still to decide (put to the user 2026-12-31): check's TestLenOfVarPartIsItsTypesCycle pins four forms as
cycles, in each of which `len` reads only an outer array's length, so K is 3 if the rule reads that part of the
variable alone: an element read alone (`len(P[1])` with `var P [2]A`, `type A [3][K]int`; and `len(V[1])` with `var
V A2`, `type A2 [2]A3`, `type A3 [3][K]int`), a field of a struct written in the variable's own declaration
(`len(S.a)`, the next paragraph), and a dereference (`len(*V)` with `var V *A`), which the rule names only as one
pointer level on the way to a field.

The same question stands for a field selected on a variable whose type is a struct written in its own declaration
(found 2026-12-30, work-7, fixing the named-array-type entry above): with `var S struct { a A }`, `type A [3][K]int`
and `const K = len(S.a)`, the rule's letter -- of the variable's type, only the declarations the field is found
through (here none) and the field's own type, of which `len` needs only the array its length is read from -- gives
K 3, while main's checker (`4653c00de`) reports A's cycle in all 6 orders, and check's
TestLenOfVarPartIsItsTypesCycle pins it, reading a field, like an element or a dereference, as needing the
variable's whole type.  So is `var W struct { b B }`, `type B [3]J`, `type J = [len(V)]int8`, `var V [len(W.b)]J`
rejected in all 24 orders.

### A method called in a length on a variable's `len` chain is still a false cycle when its receiver is an interface one of whose parents is named with type arguments, or is typed by some other initializers, or is a generic type's instance whose type argument reads the variable: `interface I : P[int8]`, `var W = mkg[int8]()`, `var W G[[len(W.m())]int8]` — 🟡 IN PROGRESS (claimed 2026-12-18, temp-5; user, offered landing the plain-receiver fix and fixing these next: "wait 8 minutes, then land, then fix next"); was 🔴 OPEN (false rejection of valid programs; found 2026-12-18, temp-5, fixing the plain-receiver forms; pre-existing, main rejects them the same way); interface values and instances DONE (binate `f88ca97ec`), aliases DONE (binate `8f76bcdbe`), another package's generic aliases DONE (binate `55d65b2c0`); initializer-typed receivers DONE (binate `0dde2ea23`)

With `type J = [len(V)]int8` and `var V [len(W.m())]J`, m's result `[3]int8`, V is "variable type cycle involving `V`"
or "invalid recursive type alias J" when W is, or points to, an interface one of whose parents is named with type
arguments (`interface I : P[int8]`, 120 of 120, in a `.bn` and a `.bni`, probed 2026-12-27 on binate `0d3307081`):
gateParentIfaces (check_len_var_gate_method.bn) still reads plain clauses alone.  The gate also follows no call
through an interface in the batch outside collection (gateIfaceMethod returns at once when the batch is not
collecting; not probed).  Fix: follow the call through those interfaces as the chain reads it.  Tests: each form
compiling in every order, as check unit tests, in a `.bn` and, where the form can be written there, a `.bni`.

Further forms, found 2026-12-30 by a review of an earlier version of binate `0dde2ea23`, each rejected in every order
by main and by that version (not yet probed on `0dde2ea23`), though valid (spec decl.var.type-acyclic: a call's head
type is its one result; any other initializer's type is read throughout it): `var W = mkg[int8]()` (a generic
function's instance), `Z.get()` (a method of a package variable), `lib.Mk()` (an imported function), `cast(T,
Z).id()`, `Y.t` (a field of a variable) and `*P`.  A variable typed by a generic's composite literal and read in that
generic's own field is a false cycle too: with `type G[X any] struct { a [len(W.b)]X; b [3]X }`, `var W = G[int8]{}`
is "cyclic type definition involving `G`", where `var W G[int8] = G[int8]{}` compiles; and with `var W = G[int8]{b:
Q}`, `var Q [len(V)]int8` and `var V [len(W.a)]int8` the checker accepts the program and IR-gen panics, "the checker
kept no record of Q for IR-gen (compiler bug)", in all 24 orders (the declared form prints 3).  Probes: the session
scratchpad's b14/rev344 (gap/, sS1, ss2 .. ss4; not durable).

Decided 2027-01-01 (user, asked whether `var W G[[len(W.m())]int8]` is valid with `type G[X any] struct { x X }` and
`func (g G[X]) m() [3]int8`: "Valid, like fields (Recommended)"): a method called on a generic type's instance needs
only what its result reads of the type arguments, as a field selected on one does (decided 2026-12-31, "5: (b)") and
as a generic function's instance does.  So `var W G[[len(W.m())]int8]`, `var W = G[[len(Z.m())]int8]{}` with `var Z =
W`, `var W = mk()` with `func mk() G[[len(W.m())]int8]`, `var W = Z` with `var Z G[[len(W.m())]int8]`, and `type BA[X
any] = Box[[len(V)]X]` with `var W BA[int8]` and `var V [len(W.Get())]int8` (Get's result `[3]X`) are valid.  Binate
`0dde2ea23` reports one cycle error for each, in every order: the first four are forms 7 to 10 of
TestDeclRecvTypeReenteredIsCycle (check_var_head_test.bn), the last the alias-argument form of
TestLenVarGateAliasRecvCycleInEveryOrder (check_len_var_gate_alias_test.bn); a method whose result reads X (`func (g
G[X]) m() X`) keeps the cycle.  To do: spell it in decl.var.type-acyclic (regenerating rule-ids.txt), then the checker
(declRecvType resolves the receiver's whole type, type arguments included), with those tests changed to the forms
compiling in every order, in a `.bn` and a `.bni`.

### A call of a field of a field read alone is a false cycle in half its orders: `const K = 16 + len(bw.s.g(1))` — 🟡 IN PROGRESS (claimed 2027-01-01, work-7/session ff6d76c5, self-drive batch 3; user: "yes, take them as a self-drive") (a valid program rejected; found 2026-12-30, work-7, probing binate `a349b8527`, which reads a selected field of an instance being built alone; split from the done entry "Two member-read sites of another package's generic's body have no test")

A call of a field of a field read alone -- `const K = 16 +
len(bw.s.g(1))` with `type SB[U any] struct { a [sizeof(U)]uint8; s S2 }`, `type S2 struct { g *func(int) [3]int8 }`
(S2 also has a method g), `type T SB[X]`, `type X struct { b [K]uint8 }` and `var bw T` -- is "cyclic type
definition involving `SB`" in 2,520 of its 5,040 orders (T declared after X among them), where binate `a349b8527`
compiles `len(bw.s.h)` through an array field h of S2, and `len(bw.g(1))` through a function field of the instance
itself, in every order; main before it was the cycle in every order of all three.  Not traced.

### Is a type argument of a generic struct's instance read when a `len` operand selects a field that does not use it? `type S[X any] struct { a [3]int8; b X }`, `var G S[J]`, `type J = [len(V)]int8`, `var V [len(G.a)]int8` — 🟡 IN PROGRESS (claimed 2027-01-01, work-7/session ff6d76c5, self-drive batch 3; user: "yes, take them as a self-drive"), decided 2026-12-31: (b); the fix's design 🔴 NEEDS DECISION (2027-01-02, after its second review round) (found 2026-12-30, work-7, the review of the fix of "A field of a generic's instance whose type is an alias reading the selecting variable is a false cycle ...", binate `1f6ef8b4c`; main the same)

Every order is a cycle ("invalid recursive type alias J" or "variable type cycle involving `V`"), as is `var G
S[[len(V)]int8]` with `type S[X any] struct { a [3]X }`: the fix of that entry resolves each type argument before it
reads the field.  Spec decl.var.type-acyclic says that a generic function's instance needs "only the type arguments
its result reads", and nothing of a field of a generic struct's instance.  Options: (a) a cycle, as now -- the
variable's declared type is its instance, whose type arguments are resolved; (b) only what the field's type reads of
its type arguments, as for a function's result -- nothing for `a [3]int8`, nor for `a [3]X`, whose length `len` reads
without X.  Decide, and spell the answer in decl.var.type-acyclic.

Decided 2026-12-31 (user: "5: (b)"): (b) -- a field selected on a generic struct's instance needs only what
the field's type reads of the type arguments, as a generic function's instance needs only those its result reads.
To do: spell it in decl.var.type-acyclic (regenerating rule-ids.txt), then the checker (binate `1f6ef8b4c`
resolves each type argument before it reads the field), with the entry's forms valid in every order, in a `.bn`
and a `.bni`.

Status 2027-01-02: the fix (self-drive batch 3, not landed) reads a declared instance's field with the type arguments
its type reads bound and the others standing for themselves (TpStandIn), and where a read needs a stand-in's
constraint (`a [len(BoxA[X]{}.m2())]int8`, m2's result calling a method on E) it reads again with that argument bound.
Two review rounds found bugs, both rooted in one thing: the stand-ins of one generic and place are identical, and an
instance formed over one is cached holding the error type of the read that needed its constraint -- against
check_as_themselves.bn's own rule that what such a read found is neither used nor kept.  Round 1: a second read of the
field found the cached error, noted no need, and IR-gen panicked.  Round 2's fix added machinery that guesses after
the fact which stand-in was at fault, and the second review found (probes in the session scratchpad's sd/b3/rev3, not
durable): (1) a read giving the error type binds every need kept for the generic, from any field or variable: `var V
[len(G.c) + len(G.c)]int8` with `var G S[JB[[len(V)]int8], A]`, c needing only Z, is a false cycle in 8 of 24 orders,
and in a `.bni`; (2) the same re-read after a genuine error adds a spurious cycle to `undefined: nope`; (3) a read
nested in another (`a [len(H.b) + len(BoxA[X]{}.m2())]int8`, H another instance of S) passes its needs to the outer
read, a false cycle in 16 of 24 orders; (4) each level of a chain of such reads reads the next twice, so checking time
doubles per level (7.2 s at 18 levels, where bnc-0.0.17 takes 0.15 s) -- a regression.

Options: (a) rework the tracking at that root, in three parts -- an instance formed over a stand-in keeps the needs
its method copies and layout made, and a read given it notes them again (in place of the needs kept per generic), so a
later read notes what the first did; notes belong to the innermost read that listens; and the needs a `len` operand's
read found are kept for the batch by operand, so a later read of it binds them at once instead of reading twice
(keepChainNeed's approach, per operand), which should make the chain's time quadratic, not exponential (not built
yet); (b) (a) with, in place of its first part, stand-ins of each read's own, so nothing formed over them is shared --
each read then forms and interns new instances; (c) (a) with a coarser re-read, every argument the field's type
mentions bound once any need is found, as the fix's first version did -- simpler, and a mentioned argument the field
does not need (`a [len(Box[U]{}.q) + len(Box[W]{}.x.Items())]int8`, U reading V) stays a false cycle; (d) leave this
entry and the call entry ("A call of a field of a field read alone", whose fix reads through the same code) out of the
batch and decide later.  Recommended: (a).  The batch's other fixes do not depend on either.

### A field chain of two hops or more on a variable declared directly as a generic struct's instance is a false cycle when a type argument reads it: `var bw SB[[K]uint8]`, `const K = 16 + len(bw.s.h)` — 🔴 OPEN (minor: a valid program rejected; found 2027-01-01, work-7, a review of self-drive batch 3's declared-instance field reads; bnc-0.0.17 the same)

With `type SB[U any] struct { a [sizeof(U)]uint8; s S2 }`, `type S2 struct { h [3]int8 }`, `var bw SB[[K]uint8]`
and `const K = 16 + len(bw.s.h)`, the program is "variable type cycle involving `bw`", with bnc-0.0.17 and with
self-drive batch 3's fixes, as are `len(*bw.s)` (`s *([3]int8)`), `len(bw.w[1])` (`w [2][3]int8`) and a method
called on the field (`len(bw.s.g(1))`, g's result `[5]int8`); the argument through an alias (`type J = [K]uint8`,
`var bw SB[J]`) is "invalid recursive type alias J".  One hop compiles (`len(bw.b)`, `b [3]int8`: K is 19), as
does each chain with a named type between (`type T SB[[K]uint8]`, `var bw T`), which batch 3 reads from SB's
declaration (declaredInstanceFieldHead, declaredInstanceFieldType).  Spec decl.var.type-acyclic, with the decision
of 2026-12-31 (a field of a generic struct's instance needs only what its type reads of the type arguments), makes
each valid: K is 19, or 21 through g.  Not traced; a likely cause: declaredInstanceField takes only a field
selected on the variable itself, so a longer chain checks its base (`bw.s`) as an expression, which resolves bw's
declared type -- the instance, whose argument reads K --, where with T between bw's type is T, not built, and the
selection reads s alone.  Test: each form in every order, in a `.bn` and a `.bni`.

### A field or function result whose length depends on a type argument standing for itself is read again with every type argument its type mentions: `a [len(Box[U]{}.q) + len(S4[W]{}.m())]int8`, m's result `[sizeof(E)]int8` — 🔴 OPEN (minor: a valid program rejected; found 2027-01-01, work-7, probing a review of self-drive batch 3; bnc-0.0.17 the same)

With `type Box[E any] struct { x E; q [3]int }`, `type S4[E any] struct { y int }`, `func (s S4[E]) m()
[sizeof(E)]int8`, `type S[U any, W any] struct { a [len(Box[U]{}.q) + len(S4[W]{}.m())]int8 }`, `var G S[J,
int32]`, `type J = [len(V)]int8` and `var V [len(G.a)]int8`, the program is "invalid recursive type alias J" with
self-drive batch 3's fixes ("variable type cycle involving `G`" with bnc-0.0.17), as is a function's result of the
same length, `func P3[U any, W any]() [len(Box[U]{}.q) + len(S4[W]{}.m())]int8` with `var V [len(P3[J,
int32]())]int8` (the same with bnc-0.0.17).  The length needs W alone -- V's length is 3 + 4 --, but a read with W
standing for itself leaves a length depending on it (standInDependent; dependentArrayResult for a function's
result), and the read is made again with every type argument the type mentions (mentionedReads), U's J among them,
which reads V.  Batch 3 reads a field again with only the type arguments whose constraints a read needed
(readFieldNeeding), but a dependent length names none.  Fix: have the read that leaves a dependent length name the
type parameters it depends on, and read again with those alone, for a field and for a function's result alike.
Test: both programs in every order, in a `.bn` and a `.bni`, V's length 7.

### A genuine cycle through a declared instance's field that a `len` operand's head reads is named after the generic: `type S[X any] struct { a X }`, `type T2 [len(G1.a)]int8`, `var G1 S[T2]` — 🔴 OPEN (minor: an error's wording; split 2026-12-30, work-7, from "A `len` operand's read of a declared instance's field names the instance twice ...")

With `type S[X any] struct { a X }`, `type T2 [len(G1.a)]int8`, `var G1 S[T2]` and `var V [len(G1.a)]int8`, every
order reports "cyclic type definition involving `S`", where main before binate `1f6ef8b4c` reported `T2`: the head's
read of G1.a builds the field from the generic's declaration (declaredInstanceFieldHead), and the cycle it finds
through T2 is reported there, in S.  `type S[X any] struct { a [len(V)]int8 }`, `var G S[int8]` and `var V
[len(G.a)]int8` is so in the orders with V before G, where main before it and the non-generic twin always report
"variable type cycle involving `V`"; the non-generic twin of the first names S in some orders on main too.  A tried
fix -- the `len` gate reading the generic's declaration ahead of a declared instance's field -- made an existing
`.bni` test name `G` (TestBniLenOfValueTypeCycle: `var X G[int8]`, `type G[T any] struct { a [len(V0)]T }`, `var V0
A1`, `type A1 [len(X.a)]int8` must name `V0`) and was dropped.  Fix: unknown -- find why the generic's read reaches
the field again where the non-generic one (resolveFieldAlone) reports the variable's cycle, and report the cycle at
the declaration the program's own chain runs through.  Test: the two programs in every order, `.bn` and `.bni`,
expecting the non-generic twin's message.

### A `len` operand whose call is rejected is followed by a cycle when the variable's element reads its length: `type J = [len(V)]int8`, `var W [4]int8`, `var V [len(W.zz())]J` — 🔴 OPEN (minor: diagnostics for an invalid program; split 2026-12-30, work-7, from "A method selected on a variable of a named pointer type is ...", whose second error it is)

`W.zz()` is rightly "cannot access field on this type", but each order also reports "invalid recursive type alias
J" or "variable type cycle involving `V`" (3 orders each).  A field selection in its place (`len(W.zz)`, `len(W.zz)
+ 1`) is the one error, and so is the call when V's element does not read V (`var V [len(W.zz())]int8`).  A named
pointer type's method call gives the same second error in every one of 720 orders (`type T [4]int8`, `func (t T) m()
[3]int8`, `type PT *T`, `var W PT`, `type J = [len(V)]int8`, `var V [len(W.m())]J`), and that form's second error is
on main too.  Why is not traced; a guess: a call in a `len` operand is typed by its result alone while the batch's
operands are queued (beginByResult), its error reported only by the full check later, so the head of `len(V)` in J
finds V's length in error with nothing reported (headErrReported) and reads V whole -- its element J, being
resolved.  Fix: unknown -- leave V's length the error type, read as reported, so nothing more is reported.  Test:
the two programs in every order, `.bn` and `.bni`, one error each.

### A missing method called on a package variable of an interface type is followed by a false cycle through the interface's other methods: `var W *I`, `var V [len(W.zz())]int8`, `interface I { m() [3]int8; n(x [len(V)]int8) }` — 🔴 OPEN (minor: diagnostics for an invalid program; found 2026-12-30, work-7, the review of self-drive batch 2; pre-existing, main the same)

`W.zz()` is rightly "undefined: zz", but in 3 of 6 orders, in a `.bn` and a `.bni`, "variable type cycle involving
`V`" is reported before it.  A field selection in its place (`W.zz`) is the one error in every order, and so is the
missing call on a struct whose other method's parameter reads V.  A method call on a package variable needs only the
declarations the method is found through, not the lengths written in the interface's other methods (spec
decl.var.type-acyclic).  Cause: unknown -- a guess: looking zz up resolves I's method set, n's signature with it,
which reads V.  Fix: unknown until traced.  Test: the program in every order, `.bn` and `.bni`, one error each.

A missing method called with the constant as its argument is followed by the constant's cycle too (found
2026-12-31, work-7, probing entry "Two member-read sites of another package's generic's body"): with `var bw B`,
`type B struct { a [3]int8 }` and `const K = 16 + len(bw.zz(K))`, main (binate `39c8c3d2a`) reports "constant
definition cycle involving `K`" before "undefined: zz" in all 6 orders; with `len(bw.zz(1))` the one error is
"undefined: zz".  With bw of another package's generic's instance (lib's `type SB[U any] struct { a
[sizeof(U)]uint8; f [3]int8 }` and `type SG[U any] SB[U]`, `var bw lib.SG[X]`, `type X struct { b [K]uint8 }`), the
cycle is the only error in 3 of 6 orders -- "undefined: zz" is not reported at all.  A call of a method of a
package variable needs only the method's result (decl.var.type-acyclic), and a missing method has none to need.

### A method called on a field held through two pointer levels reads the method's signature before the call is rejected: `type T struct { s **S }`, `var G T`, `var V [len(G.s.M())]int8`, `func (s S) M(x [len(V)]int8) [3]int8` — 🔴 OPEN (minor: diagnostics for an invalid program; found 2026-12-30, work-7, the review of self-drive batch 2; pre-existing, main the same)

Both compilers report "M: a method's receiver is looked through one pointer level only; dereference it first" and,
in some orders, "variable type cycle involving `V`": for an element's field (`var G [1]T`, `G[0].s.M()`) in 21 of 48
`.bn` orders and all 48 `.bni` orders, and for `G.s.M()` too.  The call is rejected by its receiver, so M's
parameter lengths are not needed (spec decl.var.type-acyclic).  Cause: the selector's check looks M up -- defining
it, its signature reading V -- before it rejects the receiver, and the by-name walk reads M ahead for that reason
(recvNamedTypeExpr's doc).  Fix: reject a receiver past one pointer level before the method is looked up, and read
nothing of M ahead for it (fieldRecvTypeExpr counting the last field's pointer levels too).  Test: both forms in
every order, `.bn` and `.bni`, one error each.

### An error in a generic struct's field names no instance when a `len` head reads the field while the instance's build is underway: `type S[X any] struct { a [sizeof(X) - 2]int8; g [len(V1)]int8 }`, `var W S[int8]`, `var V1 [len(G1.a)]int8`, `var G1 S[int8]` — 🔴 OPEN (minor: diagnostics for an invalid program; found 2026-12-30, work-7, while fixing the review of self-drive batch 2; pre-existing, main the same)

bnc reports `main.bn:4:15: array length is too large`, naming no instance, where `var W S[int8]` with a struct
holding only a reports `array length is too large (in S[int8], instantiated at ...)`.  W's build of S[int8] resolves
a, then g, whose length reads V1, whose head reads G1.a, S[int8] still being built.  Cause: unknown -- a guess: the
read of a under V1's resolution, which names no instance, reports first, unnamed, and the build's named report merges
into it (nameReportedError keeps the one naming none).  Fix: unknown until traced.  Test: the program, `.bn` and
`.bni`, one error naming S[int8].

### A generic alias whose target reads m variables' methods, used by each of their m types, takes check time quadratic in m: `type GA[E any] = [3 + len(B0.G3()) - 1 + ...]E` — ⏸ BACK-BURNERED (2026-12-20, work-3, self-drive batch 9: an alias instantiation needs an instance's waiting state, see the last paragraph); was 🟡 IN PROGRESS (claimed 2026-12-20, work-3, self-drive batch 9; user: "do both, as a batch"); was 🔴 OPEN 🟢 LOW (compile time; found 2026-12-18, temp-5, self-drive batch 3, timing the fix of "Generic types each reading one instance whose length reads every type's variable still take check time quadratic in their number"; pre-existing; user: "File an entry")

That entry's program (claude-todo-done.md) -- m generic types `type Box<j>[X any] struct { a [1 + len(GA[int]{})]X
}`, each with `func (r Box<j>[X]) G3() [1]X` and `var B<j> Box<j>[int]` -- with GA a generic alias takes 15.9 s of user
time at m = 2,000 (20.4 s before that fix), where GA a distinct type takes 0.48 s.  A generic alias's target is
resolved again at each use, as if written there, so m uses of an m-term target stay about m^2 (5 resolutions per
use).  Not sampled since that fix; before it, instanceInProgress (since indexed) and lenLeftToCheck under
walkDimValidation, from resolveAliasTarget's evalArrayLen, were the largest parts.  Fix: unknown -- sample it first;
one direction is keeping an alias instance's resolved target per type-argument list, as an instance is kept, where
the target reads nothing that depends on the use.  Test: the program at m = 2,000, timed (too slow for a unit test
on the VM lanes).

Back-burnered (2026-12-20, work-3, self-drive batch 9): keeping a resolved target cannot make it linear.  Counted at m =
100 and 200 (lldb hit counts; a bnc built from binate `3090166f2` with the changes since landed as `a588991e9` and
`8084e71a0`): 5m + 2 resolutions of GA[int]'s target, 3m - 2 of which wait (ClearTypeExprAnnotations), and 3m instance
builds -- a constant count a use; the m^2 is the m terms read at each.  The waits come from the program's order: each
term reads its variable on demand (batchVarOnDemand -> startReadWaits -> waitForLayoutHere), Box<j>'s instance is built
while B<j> is defined, before the later variables are, and is built again in later rounds.  With GA a distinct type the
waiting is GA[int]'s instance's, built once a round while its readers wait on it; an alias target, resolved again at
each use as if written there, has no such state, so each use reads all m terms and waits again.  A prototype keeping,
for later uses, a target that waited for nothing and reported nothing (the local branch
archive/20261220-alias-target-reuse-probe, for measuring only: it ignores the use's view, lenders and the REPL) took
3.23 s at m = 1,000 (4.55 s without it) and 13.65 s at 2,000.  Fix: give an alias instantiation, per use context, an
instance's build-and-wait state -- with what its target's resolution reads at its use (the view, the lenders and view
root, attribution, reports, the REPL's redefinitions) pinned down first, as that state's key.  Probe: work-3's
scratchpad b9/ga.py (`ga.py <m> <alias|named> <out.bn>`).

### A float constant past its type's largest finite value is accepted as an infinity: `var y float64 = 1e400` is +Inf — 🟡 IN PROGRESS (claimed 2026-12-10, work-6); DECIDED again 2026-12-10 (user: "Let's go with (a)."): a typed float constant's arithmetic is IEEE at its type, as at run time (an overflow is ±Inf, `x / 0.0` ±Inf or NaN, no error); untyped float arithmetic stays checked (an overflow or a division by zero is an error); a literal that rounds to ±Inf is an error, as is an untyped constant past float32's range at a float32 type; a `bit_cast` of an integer constant makes any value, its bits kept; a NaN an operation or conversion makes is the canonical quiet NaN; DECIDED 2026-12-10 (user: "For 6: (b).": float constant arithmetic is defined -- each operation rounded to float64, a float32 target rounding the result -- folded in constval, and every float constant checked); was ⏸ BACK-BURNERED (2026-12-08, work-6, self-drive batch 2: how a float constant expression is evaluated is undecided, below); was 🔴 OPEN, DECIDED 2026-12-08 (user: "Overflow error, underflow ok": a float constant that rounds past its type's largest finite value is an error, one that rounds to zero is allowed); was 🔴 NEEDS DECISION (a spec question; found 2026-11-30, temp-5, by a review of the untyped-receiver fix, which only inherits it; reproduced with binate main `e355fc980` plus that fix, which does not touch float constants; pre-existing)

`var y float64 = 1e400`, `var f float32 = 1e39` and `x := -1e400` compile, and print +Inf, +Inf and -Inf (LLVM;
the review saw the same on native and the VM).  §6.7 `const.overflow` says assigning a constant to a type that
cannot hold its value is a compile-time error, and §6.5 `const.float.untyped` says there is no infinity literal, but
neither says what "hold" means for a float constant, which is rounded to its type as a matter of course (0.1).
Question: is a float constant whose value rounds past the type's largest finite value an error (recommended: it
would be the one way to write an infinity, which §6.5 rules out), and is one that rounds to zero (`1e-400`) allowed?
Fix if so: a range check where an untyped float constant takes a float type (assignment, default type, constant
conversion), with conformance error tests for float32 and float64 and the spec sentence.

Back-burnered 2026-12-08 (work-6, self-drive batch 2), not started.  The decision settles a literal's value
(`1e400`, `-1e400`, `cast(float32, 1e39)`, an untyped constant naming one), but a float constant EXPRESSION has no
compile-time value: the checker and constval fold integers and booleans only, and IR-gen lowers `const C = 1e200 *
1e200` and `var f float32 = 1e30 * 1e10` at each read as run-time float64 operations (`fmul double`, then `fptrunc`
to float for a float32 target; bnc 2026-12-08), which the spec does not describe.  Checking an expression's overflow
means giving it a value.  Question: (a) check literals only now (the check rides on the untyped float type, as an
integer literal's value rides HasLitVal), expressions after a separate decision; or (b) define float constant
arithmetic -- recommended: each operation rounded to float64, as compiled today, a float32 target rounding the result
-- fold it in constval, and check every float constant, the spec saying both (§6.5, and §6.1 `const.untyped`'s "no
magnitude or precision fit-check", which the decision reverses).  Either way: ParseFloat(text, 32) rounds a literal
straight to float32, while codegen narrows a float64 (common_float.bn), so the two can differ near float32's limit.

### Run-time stack exhaustion is unspecified: not a defined panic, not undefined behaviour, not an implementation limit -- and the modes fail differently — 🔴 NEEDS DECISION (found 2026-11-03, work-1, review of the spec §18 deep-free note)

Chapter 21 says nothing about a program exhausting its stack at run time (deep recursion, or freeing a deep
structure, spec §18.2's note): it is not a defined panic (§21.8), not listed as undefined behaviour (§21.6), and not
an implementation limit (§21.4's rows are compile-time limits with a diagnostic, `conf.implementation.limits`).
The modes differ: compiled code (LLVM and native) dies with SIGSEGV (rc=139) and no message, the VM reports a
fatal "stack overflow" panic (rc=134).  Choice: make it a defined fatal error with a diagnostic in every mode (a
guard page / stack probe in compiled code), or catalogue it as implementation-defined -- a §21.4-style row whose
form is mode-dependent, like §21.5's -- or undefined behaviour.

### CI red: the slow lanes hit their job time limits — unit int-int shards, conformance int-int and comp-comp-comp — 🟡 IN PROGRESS on option (a) (claimed 2026-10-28, work-3; user: "both", then "(a)"; 2026-12-24, work-3, self-drive batch 10: the unit skip lists brought up to their rules and the unit builder-comp lane at 45 min, read as going ahead with that proposal, user: "go ahead and take those next and also work on 8-12; do so as one big self-drive batch (to the extent possible)"; conformance int-int in 30 shards, then the fork server, user: "30 shards, then fork server (Recommended)"; conformance builder-comp at 45 min, user: "45-min cap (Recommended)", and builder-comp-comp-comp at 60, user: "60-min cap (Recommended)"; e2e in chunked jobs, user: "Chunked e2e jobs (Recommended)") (filed 2026-10-28, work-3)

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
that cost, where more shards only spread it: done/plan-int-int-fork-server.md (user, 2026-12-07: "3: yes" to writing up
the design and its cost; awaiting a decision).
CI 2026-12-07 (unit run 47901477729 at c2caf6d51, conformance 47889657808 at f50034f7b, the first completed runs
with both changes): every lane inside its cap -- conformance int-int's slowest of 24 shards 52.3 min of 60 (the
estimate was ~47), unit int-int's slowest of 12 52.4 of 60 (40-44 in the five runs before), builder-comp-comp-int's
slowest 24.9 of 30.  Both int-int lanes keep ~8 min of room.  Open: the fork-server plan's decision, which would
remove the outer bni's load from each test; then close this entry.
2026-12-09 (work-3): one single-VM shard per lane is cut at 30 min again, by two format tests added on 12-08
that format ~8x slower since binate 1b6d3ed64 -- the bnfmt entry "bnfmt formats a statement of nested builtins ~8x
slower".
The perf workflow has not completed green on main in its last 200 runs (188 cancelled by newer pushes, 10 failed):
its builder-comp-int-int job is cut at its 30-min cap in every completed run since 2026-11-29 (with no output past
"mkdir -p perf-out"), and on 2026-12-08 builder-comp_native_aa64-comp_native_aa64 (macOS) ran 1 h 41 min and was
cancelled.  Shards or a cap there are a CI decision.
2026-12-11 (work-3): every unit run on main since binate `e17fb7a1d` was cancelled by a newer push; the one that ran
longest (48736229042, at `add32e6d9`, 5 h) still shows the lanes over their caps, now in check, not format (22 s in
its shard).  builder-comp-int 5/6 ran check's part for 1,029 s and was cut at 30 min in pkg/binate/vm;
builder-comp-comp-int 5/6 was cut 13 min into check's part; int-int 2/12 and 3/12 were cut at 60 min inside check
parts, and 11/12 ended at 60:02.  Over the int-int lane's 15 s line (its skip rule): check's
TestInstanceArgsReadForGenericOnly 63 s, TestIfaceInstanceCheckedAgainstOneWaitingForALayoutWhole 38,
TestOnDemandDeclIsItsPackages 32, TestBareMemberRepeatsLiteralInType 23, TestCheckTypeOverMistakeKeepsGenuineErrors
21, TestGenericInterfaceParentReportedOnce 21, TestGenericIfaceAliasIsItsTarget 15 (213 s of that part's 629);
link's TestLinkDynMachoHeaderSymbol 213 s, TestLinkDynMachoAbsoluteDuplicate 107,
TestEmitDynMachoExecLinkeditAbuts 106, TestLinkDynElfX64LargeModel 43, TestLinkArmTarget2 16 (484 s of 943).
**NEEDS DECISION (a CI change):** add those to the int-int skip lists by the lane's rule, and check's to the
single-VM lanes' too; or run check in more parts on the single-VM lanes.
**Update (2026-12-14, work-1, reading CI):** unit run 48914770306 (at binate `3bd84f131`) had four jobs cut off at
their caps: builder-comp-int-int 2/12 and 5/12, builder-comp-int 6/6, and the plain builder-comp lane (30 min; its
tests ran 24 min after 6 min of setup and were cut off as pkg/binate/vm started; check's 244 s the most).  Unit runs
at `b024de531`, `fc34c015b`, `b4e566f68` and `add32e6d9` each had 5 to 8 jobs cancelled or failed.

Landed 2026-12-26 (work-3, self-drive batch 10; user: "yes, go ahead"): binate `9e7c5d74c` -- the unit int-int skip
lists brought up to the lane's 15-s rule (check +246, irgen +2, link +13; the tests no shard reached predicted from
their single-VM times) and the single-VM and arm32 lists' check tests up to theirs (+4 each), unit builder-comp at 45
min, conformance int-int in 30 shards, conformance builder-comp at 45 min and builder-comp-comp-comp at 60, and
247_err_generic_method_result_nesting xfailed on int-int (its own entry); binate `4471e3aaa` -- `bni --serve`, through
which the conformance int-int runner loads cmd/bni once per run and forks a child per test (locally 30 tests took 32 s
of test time against 117 s run directly, with the same results); binate `da724a2c9` -- e2e in six chunked jobs per OS,
each building its tools once (BINATE_BUILD_CACHE), where each push asked for ~90 jobs per OS.  Behind them
(2026-12-24, reading CI): conformance int-int's shards each ran ~350 tests at 6-9 s, nearly all of it the outer bni
loading cmd/bni, not slow tests; and the e2e macOS jobs were cancelled before any runner took them ("The job was not
acquired by Runner of type hosted even after multiple attempts"), each push asking ~9 h of macOS time, conformance's
native aa64 job too.  Open: from CI's next completed runs, the int-int shard count with the fork server (30 is likely
more than it needs now), the six e2e chunks' times on each OS, and whether the macOS jobs get runners; then close this
entry.

Read 2026-12-29 (work-3) from CI's five completed runs of unit and e2e since that landing (unit 52196069150,
52359733102, 52360601914, 52409388650, 52417050915; e2e 52196069132, 52359733021, 52360601976, 52408564228,
52417051016) and conformance run 52417050981:
- Conformance int-int, 30 shards: every shard passes, in 15-27 min (run 52417050981): compilers 7-14 min, then 7-13
  min of tests, 1.84 s a test through the fork server; the 30 spend 313 min building compilers and 296 running
  tests.  At 15 shards a shard would take ~12 + 14-26 min, under its 60-min cap with room.  builder-comp takes 24 min
  of its 45, builder-comp-comp-comp 32 of its 60.
- Unit int-int: 6 to 8 of the 12 shards cut at 60 min in every run.  In 52417050915 each check part (shards 1-7) built
  compilers for 9-12 min, loaded check for 15-23 min (the lane's rule took ~10) and reached 136-232 of its ~415 tests,
  at ~3.3 s each (2.4-4.3 by part).  48 check tests there took 15 s or more, none on the skip list:
  TestLenVarGateAliasRecvErrorAloneInEveryOrder 1,090 s, TestAssignSharedPartsApart 952,
  TestLenVarGateAliasImportedRecvInEveryOrder 678, TestLenVarGateStructRecvInEveryOrder 415,
  TestLenCallChainCutReportsOnce 140, TestLenVarGateRecvCycleFirstAsFunction 136, TestLenChainInstanceOfTypeParam 109,
  the rest 15-74; the slowest came with binate `0cec1ece1`, `8f76bcdbe`, `55d65b2c0` and `af393318d` (2026-12-26/27,
  after the list's update in `9e7c5d74c`), and TestFieldPathForeignGenericBody (`55d65b2c0`) was still running after
  26 min at the cut.  Light shard 11, after a 33-min load, was cut by link's Mach-O thread-local tests
  (TestLinkDynMachoThreadLocalZeroSize 186 s, two more at ~97; binate `9df9fc7f7`, which that update missed).  irgen's
  two parts took 37-38 min, the other light shards 32-35.  Without such tests a check part still takes ~10 + 19 + 23
  min, 52 of its 60 (check runs ~2,900 tests here: 3,328 less the 426 skipped).
- Unit single-VM and compiled lanes: builder-comp-comp-int cut at 30 min on 1 to 3 of its 6 shards in 4 of the 5 runs
  (format 337-353 s, the entry "bnfmt formats a statement of nested builtins ~8x slower"; check's part 69-120 s);
  builder-comp-comp cut at 45 once (check 642 s), builder-comp-comp-comp in 3 of 5, builder-comp-int at 30
  once.  check takes 434 s on builder-comp, against 244 s on 2026-12-14.
- e2e: the Linux chunks took 27-55 min (each chunk's slowest an arm32 script of 11-16 min); cut at 60 min: chunk 6
  three times by proc-guard (its own entry), chunk 2 once in its apt install (725 MB, 59 min).  macOS: in each run 1
  to 4 of the 6 chunks never got a runner ("The job was not acquired by Runner of type hosted even after multiple
  attempts"; GitHub's annotation: "Due to capacity constraints, jobs targeting macOS arm64 runners may experience
  longer queue times"), and the unit native aa64 job likewise in 4 of the 5 runs; the chunks that ran took 18-42 min.

**NEEDS DECISION (CI changes):** (1) unit int-int: the skip rule again, for the tests above and the ones no shard
reached -- the last update (`9e7c5d74c`, 2026-12-26) was overrun within two days by new tests -- with check in more
parts (each part costs ~29 min of compilers and load besides its tests: 10 parts, 15 shards); or another way to keep
the lane under its cap.  (2) conformance int-int from 30 shards to 15.  (3) fewer macOS jobs per push.
Decided 2026-12-29: (2) 15 shards (user: "15 shards (Recommended)"); (1) to be rethought rather than the skip rule
again (user: "Rethink the lane"), then: check runs on the lane from a fixed allow-list, about two parts' worth (~800
tests that take under 15 s there today), and a new check test runs there only when added to it, so the lane's cost
stops growing with check's suite -- 12 shards to about 7 (2 check, 2 irgen, 3 light; user: "Fixed check subset
(Recommended)"); (3) open.
Landed 2026-12-30: (2), binate `4653c00de`; its shards' times are to be read from CI's next completed
conformance run.
Decided 2026-12-30, on (1): a check part's load (15-23 min) does not shrink with the list -- bni loads all 356
test files, ~8 min of it natively scaled (2.3 s with them, 1.3 s without), and they grew from 44,722 lines on
Dec 1 to 73,460 -- and a list spread over every file needs 336 of them for its helpers.  So the list comes from a
set of test files that uses no other file's helpers (51 files, 12,818 lines, ~800 tests under 15 s, ~20 min in
all), bni loads only those, and a new test runs there only once listed (user: "Closed file set (Recommended)").
Decided 2026-12-31, on (1): the landing rebase found the set no longer closed after 12 upstream check commits --
binate `7c645610b` and `c422180f4` made the listed check_decl_pass2_test.bn call helpers of
check_decl_batch_var_order_test.bn, which with its own helpers would add 14 files (3,701 lines).  So a hygiene
check keeps the list honest (each listed test is in the file it is listed under; no listed file uses a helper of
an unlisted test file), failing the session that breaks the set, and this break is closed by dropping
check_decl_pass2_test.bn (5 tests) from the list (user: "Hygiene check (Recommended)").
Landed 2027-01-01: (1), binate `73fa54aa3` (user: "wait 8 minutes, then land"): check runs on the unit int-int
lane from pkg-binate-check.only.builder-comp-int-int (50 test files, 797 tests), which bni's `--only` loads alone;
the lane's check skip file (the 2026-11-03 one above) is gone, and the lane runs in 7 shards, not 12.  Hygiene's
unittest-only-lists check holds the list to the rules above.  Open: the 7 shards' times, from CI's next completed
unit run; and (3).
Read 2027-01-01 (work-3), unit run 53175448232 at `73fa54aa3`: every job passed; the int-int shards took 27-58
min.  Check's parts load in 12 min (15-23 before) and run their 797 tests in 13; irgen's load in 17-20 and run in
10-12.  The light shards load for 17-37 min, and passed only by their runners' speed: gen1 built in 4.5-7.2 min
across the shards, and at a typical runner's speed shard 6 (cmd/bnld, link) would take ~72 min, past its 60.
Their loads overlap: natively, bni loads all 44 light packages in 9.8 s, and the three shards' sets in 26.5 s
between them (CI takes ~4.2 min per native second).
Landed 2027-01-02: binate `6d3cece06` (user: "yes"): the light packages slow to load on their own run with the
stack they load, as one group placed as a unit (INTINT_LIGHT_GROUPS in scripts/unittest/run.sh: bni's,
native's and link's, at 28, 33 and 28 min).  In one interleaved native run (four rounds; this Mac's times drift
between runs, so only one run's numbers compare), bni loads the three light shards' sets in 5.3, 5.7 and 4.1 s
as placed before and in 4.2, 2.1 and 3.9 s now.  At that run's ~7.2 CI minutes per native second on a typical
runner (one that builds gen1 in ~7.2 min), that is 28-45 min of load before and 15-30 now, so light jobs of
~43-48 min.  Open: the shards' times from CI's next completed unit run; and (3).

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

### Postponed abstract instances: three small gaps — a size check that does not enter them, a REPL rollback that keeps a build, and a possible missed opaque check — 🔴 OPEN; the first item ⏸ BACK-BURNERED (2026-12-16, work-3, self-drive batch 6: its fix trades completeness against an exponential, a decision, see the last paragraph) (minor; found 2026-10-26, work-7, reviews of the abstract-instance change, binate `3fc098581`)

- `partTooLarge` does not enter a postponed instance, so it can miss a too-large part reached only through one —
  something like `[1 << 62]U`, U := `*T`, in a generic that is never instantiated.
- REPL: a postponed instance that existed before a tentative check and is built inside it keeps that build after
  the check is rolled back.  Whether that can change a later answer is not established.
- Unverified (a review's low-confidence report; not reproduced): an instance still waiting for its layout when
  checkValueEmbedding runs (before finishDeclBatch) is not counted as opaque at the declaration, and since
  pointeeEmbedsOpaque stops at an instance whose type arguments cannot bring an opaque type in, a later `*G[...]`
  would not judge it again — an opaque type held by value could be accepted.  Needs a repro attempt first.

Notes on the first item (2026-12-16, work-3, self-drive batch 6, no code written).  Reproduced on main at binate
`e5d8d52b3`: with `type P[U any] struct { a [1 << 62]U }` and `type G[T any] struct { p *P[*T] }`, `func f[T any]() {
var g G[T]; _ = g }` compiles, where `var x [1 << 62]*T` in f's body is rejected and `var g G[int]` at package level
is too.  G[T]'s field's pointee P[*T] is postponed (built inside G[T]'s build, as a pointer's element), fitsTarget
takes an unbuilt instance over a type parameter as depending on it (layoutDependsOnTypeParam), and partTooLarge
(check_too_large.bn) walks its Underlying, nil.  The opaque walks build such an instance as they enter it
(buildIfPostponed, check_opaque_rules_walk.bn), and partTooLarge could do the same (not tried) -- but postponement
exists because the abstract instances a generic names behind pointers can be exponential in a chain (`type A1[T any]
struct { a *A2[*T]; b *A2[@T] }`, ...), so a size walk building each one it enters could spend the build budget and
reject valid programs (the opaque walk stops at a pointee whose type arguments can bring in no opaque type; nothing
like it bounds a size).  So: miss such a size until the generic is instantiated (what the code does), or judge a
postponed instance's size without building the instances behind its own pointers (P's declared structure with the
layouts of its arguments: *T is a word) -- a decision.  Separately, a generic declaration's own parts are not sized at
all (check_generic_own.bn: "The size limit is judged where an instance is used"): `type G[T any] struct { a [1 <<
62]*T }`, `type G[T any] struct { p P[*T] }` and `func f[T any](a [1 << 62]*T) {}` compile though their sizes depend
on no type parameter (spec type.layout.max-size judges per instantiation only a size that does), while the same in f's
body is rejected; that too is the user's call (it rejects programs that compile now).

### A 128-level chain of instantiations worked out one inside another can still overflow the stack when its levels are heavy — 🔴 OPEN (MAJOR since 2026-12-22: conformance 247_err_generic_method_result_nesting fails on builder-comp-int-int, a stack overflow where the error is expected, in conformance runs 51135086173 and 51214894244 -- a red lane; xfailed there by binate `9e7c5d74c` (2026-12-26; still failing on main after it landed, run with --check-xpass), under the slow-lanes entry, user: "xfail int-int, fix later (Recommended)"; was minor: a crash on a deep program; found 2026-12-11, work-3, validating the gen.mono.nesting bound)

The nesting bound (MAX_INSTANCE_DEPTH for signatures and results resolved alone, MAX_BUILD_NESTING for type builds;
spec gen.mono.nesting; binate `9abda284c`) bounds the levels, not the stack each level takes.  A chain begun by a
generic type's method whose result reads two growing instances (conformance 247_err_generic_method_result_nesting)
takes 3.8 MB of bnc's 8 MB stack at the 128-level cut (7,337 frames); the unoptimized unit-test build's frames are
three to ten times larger, and it overflowed there at 70 levels, so that case is a conformance test only.  A level
whose array length nests deeper expressions (pkg.source.nesting allows 512) takes more, so a 128-level chain of such
levels could overflow bnc before the bound reports.  The same class as "A long chain of interfaces whose methods'
result lengths each call the next variable's method crashes bnc" and "A chain of a generic type's methods whose
result lengths each call the next through a variable crashes the checker".  Options: run the checker on a larger
stack, a guard on the stack used that reports, or cheaper levels; no decision yet.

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

### A `len` operand in an interface's extension clause whose arguments read a method the interface inherits is rejected: `interface I : J, G[[len(f(IV.Q()))]int]` — ⏸ BACK-BURNERED (2026-12-15, work-1 self-drive batch: see the last paragraph); was 🟡 IN PROGRESS (claimed 2026-12-15, work-1, self-drive batch; user: "take on that and all of the new bugs, as part of a self-drive batch (see explorations/self-drive-bug-fixing.md); include another 5 bugs in that batch (including any new bugs you encounter along the way)"); was 🔴 OPEN (minor: a valid program rejected; found 2026-12-14, work-1, a review of the fix for an extension clause reading its own interface; on main at binate `1e4cd938f`)

`var IV *I`, `func f(a [3]int) [3]int`, `interface I : J, G[[len(f(IV.Q()))]int] { N() [3]int }`,
`interface J { Q() [3]int }` and `interface G[T any] { R() [3]int }` is valid -- the length needs f's result alone
(spec decl.var.type-acyclic: a call of a package function spells its type at its head) -- but main reports
"undefined: Q" at IV.Q() in a `.bn` and in a `.bni`, and so it does for
`len(pick(func() int { return len(IV.Q()) }))` with `func pick(f @func() int) [3]int`.  With the fix for an
extension clause reading its own interface (which marks an interface whose parents are being resolved), the report
is "cyclic type definition involving `I`" instead.  It depends on order: with `type X struct { b [K]uint8 }` and
`const K = 16 + len(IV.Q())`, which resolve I's parents while the types are collected, the `.bn` compiles and the
`.bni` is still rejected.  Q, which I inherits from J, is read while I's parents are being resolved, before I has
it; a review saw the operand checked in full (checkDimOperand) during the clause's resolution, where a head-typed
operand is elsewhere checked later (not traced further).  Fix: to design -- type such a length by its head, and
check the operand once I's parents are resolved, in the `.bn` and the `.bni`; unit tests of both forms against their
twins.

Back-burnered (2026-12-15, work-1 self-drive batch): in a `.bn`, `interface I : J, G[[len(f(IV.Q()))]int]` (no
`type X` reading K) has the clause's `len` operand checked at once because collectDecls clears Batch.Collecting
before resolvePendingIfaceParents, and no declaration is being resolved there, so lenChecksQueue is false; typing
the operand by its head and queuing it while an interface's parents are resolved (IfaceParentsResolving not empty)
would have drainLenChecks, after checkDecls, check it once I's parents are known.  `f(IV.N())`, N I's own, compiles
already.  But a `.bni` never queues (lenChecksQueue is false while BuildingIfaceScope): an importer checks each
array length's operand at once, and a `.bni`-only package is checked only there, so typing by the head alone would
lose the operand's errors (`len(f(IV.Nope()))`).  The `.bni` needs a queue of its own, checked after
resolveBniInterfaceParents in the context each operand was typed in -- a mechanism it does not have.

The same gap at a `len` head (found 2026-12-15, a review of the work-1 self-drive batch): `var IV *I`,
`const K = 16 + len(IV.P())`, `interface I : J { N() [3]int }`, `interface J : L, G2[[K]int] {}` and
`interface L { P() [3]int }`, no type reading K, is rejected -- "cyclic type definition involving `J`" on main since
binate `519a22113` (a member read through an ancestor whose parents are being resolved; "undefined: P" before) --
where the head needs P's result alone: the head is typed by its method only while the package's types are collected
(ifaceHeadSource's Batch.Collecting gate), and K is first read in the in-turn clause pass.

### Does a member read through an interface value need the interface's other methods? `const K = 16 + len(IV.P().a)` with `interface I : L { M() [K]int }` — ❓ NEEDS DECISION (a language question; found 2026-12-15, work-1, fixing "A member read outside a `len` head readies every parent of its interface")

`var IV *I`, `type X struct { b [K]uint8 }`, `const K = 16 + len(IV.P().a)`, `interface I : L { M() [K]int }`,
`interface L { P() S }` and `type S struct { a [3]int }` is "constant definition cycle involving `K`" on main
(binate `01b982b62`), in a `.bn` and a `.bni`, and so is `interface I : L2 { N() [3]int }` with
`interface L2 { P() S; M() [K]int }` (M beside P, in the parent that declares it).  P's call does not spell its type
at its head (a field of its result is read), so spec decl.var.type-acyclic has K need the type of IV, `*I`; by the
user's decision of 2026-11-01 a signature needs only a named type's declaration, not its definition, and at a `len`
head (`len(IV.P())`, P returning `[3]int`) both forms already compile, K 19: the head resolves the method's result
alone (binate `b25509fe7`).  Outside a head, the checker collects the whole interface read from, and the parent that
declares the member, so the other methods' lengths read K.  Options: (a) both are cycles -- the spec says that
needing an interface type needs its declaration's methods and those of the parent declaring the member, and the
checker stays as it is; (b) only the first is -- the interface read from is needed whole, the declaring parent's
other methods are not, and the checker resolves the member alone in a parent; (c) neither is -- a member read needs
only the selected method's signature, as at a head, and the checker resolves that method alone wherever it is
declared (a larger change: a method made before its interface is collected).  Either way, a spec sentence on what
reading a member through a variable of an interface type needs.

Since binate `519a22113` (a member read through an ancestor whose parents are being resolved), the member coming
through another parent of an ancestor whose clause reads K first -- `var IV *I`, `const K = 16 + len(IV.P().a)`,
`interface I : J { N() [3]int }`, `interface J : M2, G2[[K]int] {}`, `interface M2 : L {}`, L declaring P, no type
reading K -- is "cyclic type definition involving `J`", where it was "undefined: P": a cycle under (a), none under
(b) or (c).

### A member a generic interface's instance parent inherits is "undefined" when one of the instance's own methods reads the constant: `interface I : G[int]`, `interface G[T any] : L { M() [K]T }` — ⏸ BACK-BURNERED (2026-12-15, work-1 self-drive batch: see the last paragraph); was 🟡 IN PROGRESS (claimed 2026-12-15, work-1, self-drive batch; user: "take on that and all of the new bugs, as part of a self-drive batch (see explorations/self-drive-bug-fixing.md); include another 5 bugs in that batch (including any new bugs you encounter along the way)"); was 🔴 OPEN (moderate: a member that exists reported undefined; found 2026-12-15, work-1, a review of the fix for "A member read outside a `len` head readies every parent of its interface"; on main at binate `01b982b62` too)

`var IV *I`, `type X struct { b [K]uint8 }`, `const K = 16 + len(IV.P().a)`, `interface I : G[int] { N() [3]int }`,
`interface G[T any] : L { M() [K]T }`, `interface L { P() S }` and `type S struct { a [3]int }` report "undefined:
P" in a `.bn` and a `.bni`, also with L declared first; without X the `.bn` reports "cyclic type definition
involving `I`" and the `.bni` "undefined: P".  The non-generic form (`interface J2 : L { M() [K]int }`, `I : J2`)
compiles with the fix for "A member read outside a `len` head readies every parent of its interface" (not landed
yet) (K is 19): of a parent that only inherits P, no method is collected.  Likely (not traced): building G[int]
while I's clause is resolved builds all of G's methods (populateInstantiatedInterface), M's `[K]T` reads K, which is
being resolved, and the build waits, so the read finds no P.  Whether the instance's M is needed or not (the
decision entry "Does a member read through an interface value need the interface's other methods?"), "undefined: P"
is wrong for a member L declares, and the `.bn` and `.bni` disagree.  Fix: to trace -- report the cycle where the
build waits, or build only what the read needs; unit tests of both forms against their twins.

Back-burnered (2026-12-15, work-1 self-drive batch): a fix -- an interface instance formed while parents are readied
for a member read waits for its methods (a ReadyingParents mark; the deferral an abstract instance of an infinite
family takes), completed when code uses it -- is on binate branch
`archive/20261215-iface-instance-methods-wait-for-read`, with a unit test and conformance
spec/09-declarations-and-scope/269; with it the forms with X, and every `.bni` form, compile, K 19.  Its review
found two MAJOR regressions: (1) the mark defers every interface instance formed while the clause is resolved, an
argument's as well as the parent (`I : G[[sizeof(Q)]uint8]` with Q holding `*H2[uint8]`, and `I : G[*H2[uint8]]` in
a `.bni`), and one no code uses is never completed, so its checks as an instance (an array too large, a `Self`
constraint) never run and invalid programs compile; (2) completeMembers names no instance (buildNaming), so a
completed instance's `Self` checks are not queued and its errors lose `(in G[int], instantiated at ...)`.  The way
on: complete what the mark deferred before the batch's, and the `.bni`'s, deferred conflict checks run
(runDeferredIfaceConflicts), and name the instance in completeMembers as buildNewInstance does; and find a test the
branch's completeIfDeferred call in readyParentFor needs (none fails without it).  The review also found the fix
depends on order, as main does: an impl or a package variable naming G[int] before the read forms it with its
methods (`impl *T : G[int]`; `var GV *G[int]` first), and the read reports "undefined: P".

### A parent that only inherits a member read through it has its whole extension clause resolved: another parent in that clause reading the constant makes a false cycle (`interface J2 : L, G[[K]int] {}`) — ⏸ BACK-BURNERED (2026-12-15, work-1 self-drive batch: see the last paragraph); was 🔴 OPEN (minor: a valid program rejected; found 2026-12-15, work-1, a review of the fix for "A member read outside a `len` head readies every parent of its interface"; on main at binate `01b982b62` too)

`var IV *I`, `type X struct { b [K]uint8 }`, `const K = 16 + len(IV.P().a)`, `interface I : J2 { N() [3]int }`,
`interface J2 : L, G[[K]int] {}`, `interface G[T any] { R() T }`, `interface L { P() S }` and
`type S struct { a [3]int }` is "constant definition cycle involving `K`" in a `.bn` and a `.bni`, while G[[K]int]
as the parent of a parent of I that has no P (`interface I : J, L`, `interface J : G[[K]int] {}`) compiles with the
fix for "A member read outside a `len` head readies every parent of its interface" (binate `d4c3b5583`) (K is 19).
readyIfaceParents and readyBniParents resolve the extension clause of a parent that inherits P whole
(resolveInterfaceParents), G[[K]int] included.  (The interface read from's own clause, `interface I : L, G[[K]int]`,
is a cycle too: that is the decision entry's question, J2's clause is not.)  Fix: to design -- resolve, of such a
parent's clause, only the parents that have the member (resolveInterfaceParents takes the whole clause and records
Parents once), or decide that a parent's clause is needed whole, and say so in the spec.

Back-burnered (2026-12-15, work-1 self-drive batch): resolving, of the inheriting parent's clause, only the parents
that have the member would leave that interface with part of its Parents, which every other reader during collection
-- the conflict checks, upcasts, lookups -- would take for the whole.  The read would instead have to find the
member through the declarations, not through resolved parents: the machinery option (c) of the decision entry "Does
a member read through an interface value need the interface's other methods?" needs.  So it waits on that decision.

### An interface alias of a generic interface's instance resolved before a member read through it: a false "invalid recursive type alias" when the instance's method reads the constant, and the alias reported for a real constant cycle — 🔴 OPEN (moderate: a valid program rejected, and a cycle misreported; found 2026-12-15, work-1, a review of the self-drive batch's fix for an alias-named instance parent; on main at binate `d4c3b5583` too)

With `type X struct { b [K]uint8 }`, `const K = 16 + len(IV.P().a)`, `var IV *I`, `interface L { P() S }` and
`type S struct { a [3]int }`, `interface GI = G[int]` declared first, `interface I : GI { N() [3]int }` and
`interface G[T any] : L { M() [K]T }` report "invalid recursive type alias GI" and "undefined: P" in a `.bn` and a
`.bni`, where `I : G[int]` written directly compiles (K is 19) with the self-drive batch's deferral of an instance's
methods while parents are readied for a member read (not landed yet): resolving GI forms G[int] with its methods,
M's `[K]T` reads K, K's read of P goes through I's parent GI, being resolved.  And `interface GI = G[[K]int]` (G's
method `Q() T`) -- a real cycle, the instance needing K -- reports the same two errors, where `I : G[[K]int]`
reports "constant definition cycle involving `K`".  Fix: to trace -- form the instance an interface alias names,
while declarations are collected, without its methods, as a parent readied for a member read is (ReadyingParents),
and report a cycle through an alias being resolved as the cycle it is; unit tests of both forms, `.bn` and `.bni`.

### A generic interface's own declaration, resolved while an extension clause naming its instance is resolved in its turn, reads the constant a member read through that clause's interface is for: a false "cyclic type definition" — 🔴 OPEN (minor: a valid program rejected; found 2026-12-15, work-1, fixing "A member a generic interface's instance parent inherits is undefined" in the self-drive batch; on main at binate `d4c3b5583` too)

`var IV *I`, `const K = 16 + len(IV.P().a)`, `interface I : G[int] { N() [3]int }`,
`interface G[T any] : L { M() [K]T }`, `interface L { P() S }` and `type S struct { a [3]int }` report "cyclic type
definition involving `I`" in a `.bn`, in any order of G, I and L, where with `type X struct { b [K]uint8 }` before
K, and in a `.bni`, K is 19 with the batch's deferral of an instance's methods while parents are readied for a
member read (not landed yet).  Forming G[int] in I's turn (resolvePendingIfaceParents -> resolveInterfaceParents ->
buildNewInstance) flushes the layout waits (flushLayoutWaits), which resolves G's own declaration abstractly
(resolveAbstractAgain -> resolveGenericTypeDeclAbstractNow), M's `[K]T` among it; K's read of P meets I's parents
being resolved (parentsNotBuilt) and reports the cycle.  Deferring the instance's methods in that pass as well
changes nothing (tried).  Fix: to trace -- resolve the generic's own declaration outside the clause's resolution, or
let K's read wait there; unit tests of the forms.

Since binate `519a22113` (a member read through an ancestor whose parents are being resolved), the same through an
ancestor -- `interface I : J { N() [3]int }`, `interface J : G[int] {}` with G and L as above, or one level more (J
: M) -- is "cyclic type definition involving `J`" (`M`), where it was "undefined: P"; the fix and its tests should
take those forms too.

### A member read inside a layout that waits, through an interface whose other parent's clause is resolved within that layout, is a false cycle in a `.bn` — 🔴 OPEN (minor: a valid program rejected; found 2026-12-15, a review of work-1's self-drive batch; rejected on main too)

`var IV *I`, `var IW *W`, `interface A : H[Box[int]] {}`, `type Box[T any] struct { a [KB]T }`,
`const KB = 16 + len(IW.Q())`, `interface W : B {}`, `interface B : G2[[K2]int] {}`, `const K2 = 16 + len(IV.P())`,
`interface I : A, B {}`, `interface H[T any] { P() [3]int; Z() T }`,
`interface G2[T any] { P() [3]int; Q() [3]int; Y() T }` and `const K = len(IW.Y()) * 1000 + len(IV.Z().a)` print
19019 from a package whose `.bni` declares them since the work-1 self-drive batch landed (binate `5f4e8b0c8` to
`519a22113`; "undefined: P" before).  In a `.bn` it was "undefined: Q" and "undefined: P", and since binate
`519a22113` it is "cyclic type definition involving `B`", in both orders of I's parents (with that change's first
version `I : A, B` compiled and `I : B, A` did not).  B's parents begin to be resolved inside Box[int]'s layout,
which A's resolution opened; the read of P through I meets B's resolution, begun after that layout, so the layout
cannot wait for it and the cycle is reported (parentsNotBuilt) -- though the in-turn pass resolves B's clause again.
Fix: to design -- let such a layout wait when the inner resolution is redone in its turn, or resolve the clause the
read needs outside the layout; a unit test of both orders against the `.bni`'s value.

### A method `len` head on a variable whose declared type is a generic interface's instance, the method a parent's, is a false cycle when the interface has a member of its own taking the instance's size — ⏸ BACK-BURNERED (2026-12-16, work-1 self-drive batch: traced, see the last paragraph); was 🟡 IN PROGRESS (claimed 2026-12-16, work-1, self-drive batch; user: "then work on the newly-filed bug as part of a 10-bug self-drive batch"); was 🔴 OPEN (minor: a valid program rejected; found 2026-12-08, work-7, the review of the fix for "A method `len` head on a variable whose own resolution builds its instance type"; pre-existing, bnc-0.0.17 alike; narrowed 2026-12-11, work-1 self-drive batch, binate `88c9fe37c` fixing the alias and own-method forms)

With `interface PG[V any] { H(x int) [3]int }`, `interface Ifc[U any] : PG[U] { G(u [sizeof(U)]uint8) int }`,
`var bw *Ifc[X]`, `type X struct { b [K]uint8 }` and `const K = 16 + len(bw.H(K))` is "constant definition cycle
involving `K`" (also with `: PG[int]`, and with a non-generic parent the batch declares); K is 19.  Without G it
compiles, on main before the batch too; with H declared by Ifc itself it compiles since that commit.  Looking for
the method among the parents' declarations in resolvingVarMethod (tried in the batch) changed nothing: the cycle
closes elsewhere, not traced -- likely where Ifc[X]'s instance takes its parents' methods while X is laid out.  (A
non-generic alias, `type BA = Box[X]` with `var bw BA`, reported "invalid recursive type alias BA" beside the cycle;
not rechecked.)  Fix: to trace; a unit test of the form beside TestResolvingVarMethodHeadAliasAndIface.

Back-burnered 2026-12-16 (work-1 self-drive batch), traced in two parts.  (1) The by-name walk's resolvingVarMethod
(check_var_resolving_head.bn) looks only at the interface's own methods, so the walk reads the call's argument, K,
and reports K's cycle; a search of the declaration's parents as the parent search reads them (parentRefOf, aliases
followed) finds H while `bw`'s type is resolved -- kept, with a test of six forms, on the local branch
archive/20261216-len-head-inherited-method-walk.  (2) With it the program is still K's cycle: a later walk of K,
once `bw`'s resolution has ended, meets Ifc[X] in progress with no methods and no parents.
populateInstantiatedInterface resolves an interface instance's methods before its parents, and G's
`[sizeof(U)]uint8` waits for X's layout, which reads K, so the parents are never reached; methodHeadDecl's
ifaceHeadSource then finds nothing.  The own-method form passes because H is copied onto Ifc[X] before G waits.  Fix
(a design choice with a wide reach): resolve an interface instance's parents before its methods (the method-conflict
check after both), or let the head search find a waiting instance's method through its generic's declaration, as
instanceGetsMember does, its result resolved for the instance's type arguments through the parent chain.

### A method read through an interface whose parent instance is being formed is a false cycle, though the instance already has the method: `interface I : GI[int] {}`, `interface GI[T any] { P() [3]T; Q() [len(IV.P())]T }` — ⏸ BACK-BURNERED (2026-12-17, temp-5, self-drive batch 2: NEEDS DECISION, see the last paragraph); was 🟡 IN PROGRESS (claimed 2026-12-17, temp-5, self-drive batch 2 of 12; user: "go ahead and do another batch"); was 🔴 OPEN (minor: a valid program rejected; found 2026-12-16, a review of work-1's self-drive batch; on main at binate `fe0d2446d`)

`var IV *I`, `interface I : GI[int] {}` and `interface GI[T any] { P() [3]T; Q() [len(IV.P())]T }`, with a main
printing `len(IV.Q())`, report "cyclic type definition involving `I`" in a `.bn`; through `var GV *GI[int]`
(`Q() [len(GV.P())]T`) it compiles, and so does `I : J` with J the same interface written non-generic -- 3 either
way.  Resolving I's clause forms GI[int], whose methods are resolved in order, P first; Q's result reads IV.P()
through I, whose parents are being resolved (parentsNotBuilt) -- they are written to I only once the clause is
resolved -- so the read meets that resolution and the cycle is reported, though GI[int] already has P.  Not checked
in a `.bni`.  Fix: to design -- let a read through an interface whose clause is being resolved find a method the
parents resolved so far already have (write the parents as they are resolved, or consult the resolution's own list);
a unit test of the forms, `.bn` and `.bni`.

Back-burnered (2026-12-17, temp-5, self-drive batch 2): NEEDS DECISION -- which reads through an interface whose
clause is being resolved are cycles.  Binate `01b982b62` made every such read "cyclic type definition involving
`I`", which TestIfaceParentsReadInOwnClause and TestIfaceParentsAliasOfInstance pin; spec iface.extend says nothing
either way.  A draft (binate branch `archive/20261217-iface-parents-so-far`, with unit tests of six forms in a `.bn`
and a `.bni`) reads a method from the parents resolved so far and from the parent instance being formed
(parentsSoFar, ifaceMethodNow): this entry's program compiles, and so do `interface I : J, G[[len(IV.Q())]int]` (Q
from J) and the alias form, which those two tests pin as cycles; but by reasoning (not run) `I :
G[[len(IV.Q())]int], J` stays a cycle, J not resolved yet when G's argument is read, so what compiles depends on the
clause's order.  Options: (a) the draft, order dependence and all; (b) only the instance being formed, while its own
methods are resolved: this entry's program compiles, a read in the clause's own type arguments stays a cycle (by
reasoning, not run: the two pinned tests unchanged), and so does `I : K, GI[int]` with GI's Q reading K's R; (c)
every such read stays a cycle, and this entry is won't-fix; (d) a read of a method m resolves only the parents that
provide m, found by name from their declarations (ancestors included), wherever they stand in the clause, and is a
cycle only when one of them is a parent the read itself decides (a type argument of G reading a Q that G provides):
no order dependence.  Recommendation: (d) -- as a `len` operand needs only what its head reads (spec
decl.var.type-acyclic), the read needs only the method's providers; it is the most work.

### A chain of `len` heads nesting through a formed type argument takes about 50 times as long on main as it did days before — ⏸ BACK-BURNERED (2026-12-14, work-3, self-drive batch 5: the fix needs a rule for keeping a head resolved while instances are built, see the last paragraph); was 🔴 OPEN (minor: compile time; found 2026-12-14, work-3, timing a review probe of self-drive batch 5)

The program: `type G[E any] [sizeof(*E)]uint8`, then for i = 0 .. N-1 `type A<i>[E any]
[len(G[[len(A<i+1>[E]{})]uint8]{})]uint8`, `type A<N>[E any] [3]uint8`, `type T1 = [K1]uint8` and `const K1 = 16 +
len(A0[T1]{})` (G forms its argument, so each head resolves the next generic's instance in full; past 128 levels
it is rejected at the build nesting bound, one error per later generic).  User CPU of `bnc --emit-llvm` on it:
- a compiler from main at binate `c23f8164d` (2026-12-12): N = 100 1.53 s, N = 200 10.78 s, N = 400 75.13 s;
- a compiler from main at binate `3bd84f131` with an unlanded checker change (`len` heads looking through other
  generics' lengths, which reads this chain the same way): N = 400 1.77 s; one built from the change landed as
  binate `9abda284c` on an older main: 1.56 s.
So it grows about as N cubed, from a commit in `3bd84f131..c23f8164d`.  A sample of the N = 400 run shows the
time under the head's recursion (lenChainType -> formedTypeArgsResolve -> resolveTypeExpr -> evalArrayLen ->
lenOperandType -> initHeadType -> lenChainType -> lenChainGeneric -> lenChainGenericDecl -> ...), its top frames
allocation (rt MemZero, Refcount, free, malloc), lenChainGenericDecl itself, `slices.Append` of `@types.Type` and
`@ast.Decl`, a typeIdentity table's Get, enterAsThemselves and a destructor of a `[][]@types.Type`.  Candidates:
binate `70ff35cf9`
(a len head that needs a constraint takes the type arguments; it adds enterAsThemselves, whose three stacks grow by
`slices.Append`, a copy of the whole stack per level), `28a4ad321` and `c23f8164d` (a type parameter standing for
itself).  The appends alone are about depth squared per chain, far too little for 75 s, so the cause is not found.
Fix: build the compiler at each candidate to find the commit, sample it, and remove whatever repeats per level (the
stacks into `vec`s in any case).  The probe's generator: the session scratchpad's rv5/gen_d.py `nest` (not durable;
the program above is the whole of it).
Found (2026-12-14, work-3): it is binate `70ff35cf9` -- compilers built at it and at its parent `6ae31c649` take
61.49 s and 1.47 s at N = 400 (8.94 s and 0.48 s at N = 200).  Counted under lldb at N = 30, lenChainGeneric runs
2,851 times at the parent and 11,841 at `70ff35cf9`, each now also cloning the declared type and entering its type
parameters as themselves; at N = 60 the parent's 11,101 grow as N squared, and `70ff35cf9`'s did not finish in ten
minutes.  The cause: lenChainGenericDecl (check_len_chain_named.bn) resolves a copy of the generic's declared type
(`lenChainType(c, ast.CloneTypeExpr(d.TypeRef))`), so what one head's resolution records on the nodes (LenKnown,
LenVal, an operand's type) no longer serves the next, and every head re-resolves the rest of the chain.  Resolving
the stand-in path (`themselves`) on d's own nodes again, the copy kept for the type arguments' path, brings N = 400
back to 1.64 s -- and check's TestNeedChainsAreLinear then does not finish (the test run's 25-minute timeout
ended in it).  Why is not traced; a guess: the nodes also carry what the generic's own declaration check recorded,
with its constrained type parameters, so a need for a constraint goes unnoticed.  The fix in reach is to keep the
stand-in resolution's result per batch, as lenChainGenericFor keeps one for type arguments (keepInstanceChain),
not when it reached a generic already on its chain (headGenericReentered
gives the stand-in path nil there), hit the nesting bound (Overflowed), noted a need, waited, read a placeholder,
or the generic declarations changed (Gen).  But resultKeepable also refuses a result made while an instance is
built, and these heads are all read inside builds (G's instance for the formed argument; the nesting error comes
from buildInstance): kept there, a result could name an instance that build later discards.  So it needs a rule for
when such a result may be kept -- one that only holds types built outside the discarded work, say -- which is
`70ff35cf9`'s design to settle.  Experiment scripts and compilers: the session scratchpad's a5/f198 (exp1.sh,
count.sh, bisect.sh; not durable).

### A declaration's own cycle, found inside a variable's check on demand while the package's types are collected, is never reported: the "needed" message, or another declaration's error, stands alone — ⏸ BACK-BURNERED (2026-12-18, temp-5, self-drive batch 3: needs a decision on how a dropped check's errors are attributed); was 🟡 IN PROGRESS (claimed 2026-12-18, temp-5); was 🔴 OPEN (minor: a program rejected without its own error; found 2026-12-18, temp-5, probing the stand-in watch's selection walk; pre-existing: main the same)

With `type T1 [len(V)]uint8` first (V is checked on demand while T1 is collected), `type N1 N2`, `type N2 N1`
and `var V = [1][sizeof(N1)]int8{}[0]`, bnc reports only "the type of `V` is needed while the package's types are
collected ...: declare its type"; with N1 and N2 declared before T1 it reports "cyclic type definition involving
`N2`".  Lost the same way: `type N1 struct { n N1 }`, `type N1 [sizeof(N1)]int8`, `type N1 [2]N1`, a constant cycle
(`type N1 [K]int8`, `const K = K2`, `const K2 = K`), an alias cycle (`type A1 = A2`, `type A2 = A1`, `sizeof(A1)`),
a generic holding itself by value (`type GR[U any] struct { g GR[U] }` or `[2]GR[U]`, `sizeof(GR[int])`), and the
generic cycle `type GC[U any] GC2[U]`, `type GC2[U any] GC[U]` reached through `len(GC[*E]{}.f)` in a generic's
field length.  Kept: a generic alias's cycle, an interface extension cycle, and errors that are no cycle (later
passes report them again).  A bnc built from main (binate `dc8ea7ac8`) the same.

Cause: endVarOnDemand (check_decl_batch_var.bn) drops all V's check on demand reported when it has errors of its
own, reporting again only what stands (variable and result type cycles, ConstErrs, NestCuts, InstErrs); a type
collected, an alias or a constant resolved inside the check stays so, and its cycle is never found again.  ConstErrs
misses a constant's cycle: errConstCycle reports it at the start step of the re-entered constant's read, outside every
finishConstByName window.  V's check done again then finds a length left without a value by the error type, a
silent poison, and with nothing reported since the batch began, reportUnpaidPoisons reports the "needed" error.
Related, the same cause: with `type N1 struct { x int; x int }` the duplicate field is reported and so is a
spurious "needed" -- the error found inside V's check counts as V's own (ownChecksSince), V is deferred, and its
check done again reports nothing and meets no poison.

Tried: recording the cycles errCyclicType, errConstCycle, errRecursiveAlias and the by-value report make while types
are collected as standing, reported again where a check is dropped.  Each form above then reports its declaration's
error alone, but 38 stand-in tests fail: a cycle found inside V's check can run through V -- T1, being collected,
read again (`cyclic type definition involving `T1``), or a generic whose chain reaches T1 (`HF`, `GB`) -- and V's
type cycle, found when its check is done again, stands for it.

Decision needed: (a) undo what a dropped check collected or resolved -- a type's underlying cleared and its
TypesCollected / TypesPrepared entries and annotations removed, as collectTypeOnDemand does when a frame waits; an
alias reopened; a constant unresolved -- so that collection does it again in its turn, where a cycle through V
reads V's stand-in and reports nothing (it answers the duplicate-field form too); or (b) count a cycle as standing
only when what it re-enters was not in progress when the check began (TypesCollecting, ConstResolving, an alias's
state, a generic's chain, below the check's marks), which each cycle-reporting site must then tell.  Tests: the
forms above in check's tests, each reporting its declaration's error alone (the generic GC form reports GC's and
GC2's cycles).

### A generic interface's method size error, found while a variable read early is checked, is reported at the variable's use, not at the method — ⏸ BACK-BURNERED (2026-12-16, work-3, self-drive batch 6: the trace above is wrong, and the fix picks one position for every phase, a choice: see the last paragraph); was 🔴 OPEN (minor: an error at the wrong position in a program rejected anyway; found 2026-12-15 by a review of work-3's self-drive batch 5 change "an instance's error is not a variable's check's own" (binate `09ff4975a`); pre-existing: main at binate `68e00e8be` the same)

```
type T1 [len(V)]uint8
interface I[T any] {
	m(x [1 << 30][1 << 30][sizeof(T) << 30]uint8) int
}
var V = [1][sizeof(*I[int64])]int8{}[0]
```
reports "type is too large" at V's `I[int64]`; with nothing reading V while the package's types are collected (`type
T1 [3]uint8`) it is reported at the method, where type.layout.max-size puts it.  Per the review's trace (not traced
again): the instance's pending size check runs from flushPendingChecks inside V's check on demand, its error names no
instance, so it is not kept as an instance's error is, and is dropped with V's deferred check, whose check done again
reports it at the use.  Fix direction: keep such a check's error as its instance's (it stands, as the instance stays
formed), or keep pending checks from running inside a variable's check on demand.  Test: conformance spec/09
269_err_early_read_iface_size_at_method (`.xfail.all`, binate `07b9e4e0e`).

Notes (2026-12-16, work-3, self-drive batch 6).  The trace above is not what happens: V's check sizes no method.
Formed while the package's types are collected, a use's user-facing checks are deferred (collectionDefersChecks, in
instantiateGenericDeclWithArgs), so I[int64] is built for its identity only (populateInstantiatedInterface with
userFacing false: no requireMethodSized), and its methods are sized when the use's check is replayed
(recheckDeferredConstraints -> requireInstantiatedIfaceMethodsSized), at the use.  So reading V early is one case of
it: on main at binate `e5d8d52b3`, with that I, `type S struct { p *I[int64] }` and `var V *I[int64]` report "type
is too large" at their use (the field's type, the variable's), and `var p *I[int64]` in a function body at the
method -- as an instance an impl-match probe built first (speculatively) is sized at its first user-facing use.
Recording the deferred sizing's errors as the instance's (noteInstanceError, tried) changes no output.  Fix: report
the size error at one place whatever phase builds the instance -- at the method, naming the instance (`(in I[int64],
instantiated at ...)`, as other instance errors are, gen.mono.check), which needs requireInstantiatedIfaceMethodsSized
to find each method's declaration in the generic's body; or at the use everywhere.  Either moves existing diagnostics
(the field and variable forms, or the body form), so which is the user's choice.  Test 269 stays expected to fail;
the field, variable and body forms go into check's tests with the fix.

### asm Mach-O writer: init / fini / preinit arrays are rejected — map them to `__mod_init_func` / `__mod_term_func`? — 🔴 NEEDS DECISION (found 2026-10-15, work-2, review of the section-flags change)

The Mach-O writer (`machoSectionsOk`, pkg/binate/asm/macho/macho_sect.bn) rejects a section named
init_array / fini_array / preinit_array (alone or with a "." suffix): written as an ordinary `__DATA` section,
as it was before, its functions would silently never run.  The Mach-O equivalent of an init array is
`__DATA,__mod_init_func` (S_MOD_INIT_FUNC_POINTERS), of a fini array `__mod_term_func`
(S_MOD_TERM_FUNC_POINTERS); preinit arrays and priority suffixes (`init_array.N`) have none.  Decide: map
init_array / fini_array to them (and keep rejecting preinit and suffixed arrays), or keep rejecting.  Also
open: note sections (note*) — SHT_NOTE on ELF — are ordinary sections on Mach-O, which has no notes.

### Thread-local storage in the assembler and bnld (the TLS series) — 🟡 IN PROGRESS (claimed 2026-10-17, work-2; stages 4–5 and 6a landed 2026-12-08, 6b and 7a1 2026-12-10, 7a2, 7b1 and 7b2 2026-12-11, 7b3a 2026-12-14, 7b3b, the x0 follow-up, 7b3c, 7c1 and 7c2 2026-12-15, completing stage 7, in work-2's 2026-12-07 self-drive batch (user: "roll it in with another self-drive batch (of 10 total?)"); stage 8 landed 2026-12-20, 9a and 9b 2026-12-22; user: "let's continue with the items on the list"; scope user 2026-10-09: "All, staged"; 2026-10-17: "All three arches (Recommended)")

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
`rip` anywhere — `ab5e933e5` (2026-11-11).  Stage 3 is complete.  Stage 4, the arm32 operators (`(TPOFF)` ..
`(TLSDESC)`, `(TLSCALL)`, `.tlsdescseq`) — landed binate `09981b734` (2026-12-08).  Stage 5, bnld's template
(PT_TLS) and local-exec, all three arches, static and dynamic links — landed binate `4a0c7ff01` (2026-12-08; the
design and what lld and GNU ld do are in plan-tls.md).  Stage 6a, initial-exec for the program's own
thread-local storage (which clang writes for every `extern __thread` access, even without -fpic) — landed binate
`463a14a3d` (2026-12-08).  Stage 6b, initial-exec for a shared library's thread-local storage (a GOT slot the
loader fills by R_X86_64_TPOFF64 / R_AARCH64_TLS_TPREL64) — landed binate `7e70963b0` (2026-12-10; arm32's
R_ARM_TLS_TPOFF32 waits for "bnld: no dynamic arm32 link").  Stage 7a1, x86-64's general- and local-dynamic
sequences rewritten in an executable as lld and GNU ld rewrite them (GCC's large model as GNU ld does) — landed
binate `3726bd3e8` (2026-12-10).  Stage 7a2, x86-64's TLS descriptor sequences (-mtls-dialect=gnu2) rewritten
the same way, with bnld's own _TLS_MODULE_BASE_; initial-exec's rewrite now drops a stray REX2 / EVEX B bit, and
every rewrite stays inside its input section — landed binate `b4e566f68` (2026-12-11).  Stage 7b1, AArch64's
TLS descriptor sequences (ADRP / LDR / ADD / BLR: clang's -fpic code, GCC's default) rewritten with lld's bytes
— landed binate `4a74f972f` (2026-12-11).  TLS descriptor sequences that are not whole (x86-64 and AArch64;
both linkers accept them) rejected — landed binate `8870a1011` (2026-12-11).  Stage 7b2, bnas's GNU-as
AArch64 TLS operators, which clang lacks (after the scalar FP encoders' move to asm/aarch64/isa/fp, binate
`b024de531`, made room in isa.bni) — landed binate `3bd84f131` (2026-12-11).  Stage 7b3a, AArch64's
local-dynamic sequences (GNU as's), DTPREL offsets and _TLS_MODULE_BASE_ linked with GNU ld's bytes (but the
block's aligned start where GNU ld adds 16) — landed binate `90296cf76` (2026-12-14).  Stage 7b3b, AArch64's
general-dynamic sequences (GNU as's) linked with GNU ld's bytes (the MOVW form against a library's variable
rejected, user 2026-12-13: "let's reject"; an ADRP not into x0 too, user 2026-12-14) — landed binate
`46beaa2d5` (2026-12-15).  As one batch (user 2026-12-15: "do the x0 follow-up and 7b3c as a batch"): the
general- and local-dynamic sequences through x0 (the ADD reads x0; bnld's extension, approved at landing:
the local-dynamic ADRP and the MOVW form's MOVZ / MOVK into x0, its ADD of x0 and another register) —
landed binate `8f7c9d224`; stage 7b3c, the tiny and large models' TLS descriptors linked with GNU ld's
bytes (the tiny sequence laid out as GNU ld rewrites it) — landed binate `03e624646` (2026-12-15).
Open (asked 2026-12-15): whether 7b1's small-model descriptor ADRP and ADD must go through x0 too.  Stage
7c1, arm32's general- and local-dynamic GOT pairs (the call kept, as lld and GNU ld) — landed binate
`5dff9a940` (2026-12-15).  The 7c1 review's follow-up (user 2026-12-15: "fix the follow-up bug in a
separate commit, then continue with 7c2 (where you can go with your recs)"): a dropped section's
relocations need no GOT slot or import (collectDynGotSlots, gotBaseRelocated, classifyImports) —
landed binate `a43a84a01` (2026-12-15).  Stage 7c2, arm32's TLS descriptors rewritten into GNU ld's
local-exec form for every symbol, the Thumb call's nop chosen from the build attributes (user
2026-12-15: "continue with 7c2 (where you can go with your recs)") — landed binate `571c471e2`
(2026-12-15); stage 7 is complete.  Stage 8, thread-local storage in scripted layouts (user 2026-12-19:
"go ahead with stage 8"; a layout declaring its segments declares PT_TLS: "Declared, as lld
(Recommended)"; a `.tbss` leaves its region's cursor alone: "No, as GNU ld (Recommended)"; AlignOf the one
new call: "ALIGNOF only (Recommended)") — landed binate `4bc3c6625` (2026-12-20).  Stage 9, Mach-O TLV
(as plan-tls.md has it) — started 2026-12-21 (user, asked whether to start it: "yes"); arm64 only,
x86-64's waiting for an x86-64 Mach-O link, an entry of its own (user 2026-12-21: "arm64 now, x86-64
later (Recommended)").  Stage 9a, a pointer-sized data word naming a libSystem symbol bound where it
sits, as both linkers bind it (user 2026-12-21: "Any data word (Recommended)") — landed binate
`ea6f0680c` (2026-12-22).  Stage 9b, the template, the descriptors and the TLVP relocations, after the
Mach-O reader's relocation half moved to a file of its own (binate `ffee5b0ba`) — landed binate
`9df9fc7f7` (2026-12-22; what its review found ld64 and lld do is in plan-tls.md); stage 9 is complete.
Next: stage 10, the e2e runs (C `__thread` linked by bnld and run on each target, checked against clang
+ lld) — 🟡 started 2026-12-22 (user: "yes, go ahead and start stage 10"), after a 9b follow-up, in
progress: the Mach-O bind stream lists an import's sites in ascending address order, as ld64 and lld
list them (user 2026-12-22: "listing bind sites in ascending order seems fairly standard, so maybe we
should?").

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
Those two compile on main now (rechecked 2026-12-10).  A `.bni` variable whose length reads a variable typed by a
later named type is an entry of its own, below.

### aa64 text assembler: clang-valid instruction families still rejected (completeness) — 🟡 IN PROGRESS (listed 2026-09-26; claimed 2026-09-27, work-2/session; a rejected line's bytes in work-2's 2026-12-07 self-drive batch (user: "roll it in with another self-drive batch (of 10 total?)"); user: "Next, after this lands", then "yes"; landing family by family)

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
**Also open (found by reviews, 2026-09-29):** (x64's Intel-syntax parser reads a '$'-leading operand -- `call $foo`,
`mov rax, $5` -- as a symbol `$foo` / `$5`, which clang rejects; GNU as 2.46 reads it alike, R_X86_64_PLT32
`$foo` and R_X86_64_32S `$5`, so bnas keeps GNU as's reading: checked 2026-12-08, no change.)  And
aarch64 `bl sym@PLT` / `b sym@PLT` is accepted and the `@PLT` dropped (a plain branch fixup) on both formats:
clang rejects `@PLT` on Mach-O ("invalid specifier"), and on ELF keeps a temporary target's own symbol for it
(`R_AARCH64_CALL26 .Lg`, where we relocate against the section — the same linked result).  Fix: carry the
specifier into the fixup (a PLT branch kind), which the Mach-O writer rejects and the ELF writer keeps against
the label (found 2026-09-30 by the review of the local-labels commit).  x86-64's branches carry it already
(binate `9d1234e36`: `call` / `jmp` / `jcc` / `xbegin sym@PLT` are FIX_PLT32, R_X86_64_PLT32 on ELF, and an
error on Mach-O).

### Loud miscompiles / wrong rejections found by the forwarder audit (not forwarder-specific) — ⏸ BACK-BURNERED (2026-12-09, work-1 self-drive batch: the one item left, below; three moved to done); was 🟡 IN PROGRESS (claimed 2026-09-26, work-1 — user: "take on the bugs that you filed"; found 2026-09-26, work-1; agents' repros; re-verified 2026-12-08 on binate main `186a44e56`, six items moved to done)

Each needs a test (xfail'd) + triage; grouped here so none is lost.
- ⏸ BACK-BURNERED (2026-12-09, work-1 self-drive batch: a multi-part change, below; reproduced on binate main
  `186a44e56`: "cannot define methods or impls on types from other packages", where `impl *home.S : Peeker`
  compiles) **`impl *home.Box[T] : Peeker[T]` in a third package is rejected**, though `iface.crosspkg.no-orphan`
  allows impls in any package and the non-generic `impl *home.S : Summer` is accepted.
  What a fix takes: resolveGenericReceiverDecl (check_decl_func_generic.bn) finds the generic only among the
  package's own declarations (lookupGenericTypeDeclPkg(c, "", name)) and needs another package's, with a stand-in
  for its placeholder (an imported generic's symbol has no type); the impl's abstract checks; and IR-gen, which keys
  an impl on GenericMemberType identity, must emit each instance's satisfaction entries and vtables at the packages
  that use the instance through the impl -- which may import only the type's package -- with the impl visible there
  (iface.crosspkg.no-orphan, spec ch. 7b's per-impl-site satisfaction entries).  IR-gen's mintPrivateImplRows also
  passes gc.PkgPath as the type's defining package to typeInstanceCopy, which names the copy's instance for the
  type's own package: it must pass that package (found reviewing binate `3de6e7375`; no program reaches it while the
  checker rejects such an impl, checked 2026-12-09).
- **Spec mismatch:** moved to its own entry, "Spec vs code: a pure forwarder's object defines its package accessor".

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
elimination's per-function context (`b3737f3e6`); the native allocator's block live sets by a walk back from each
value's uses, the bitsets kept where the walk would cost more (`c6ed2bf63`); PlanFrame's alloca sharing by walks
from each slot's accesses, the bitsets kept where the walks would cost more (`751444e13`).  Open, measured on
native aarch64 with N loops `for i := 0; i < x; i++ { s = s + i }` (the loop shape) and with N locals declared at
the top, each used in its own loop (the dense shape: every local is live in every block):
- at -O1, the loop shape 1.24 / 2.24 / 4.67 s at 16,000 / 32,000 / 64,000 loops (about 2x per doubling; the
  profile is flat, nothing above about 4% at the top of the stack).  The dense shape 2.49 / 9.66 / 38.8 s at
  4,000 / 8,000 / 16,000 locals, 3.8 / 4.6 / 6.0 GB peak (4x per doubling), 82% of it in BuildIntervals:
  collectBlockRanges makes a range for each value live in each block, N x N here, as every block's live set
  holds every local.  Any per-block liveness is quadratic in this shape; a configurable limit that fails early
  is the user's suggestion for degenerate inputs (2026-12-10, on the clang -g ring);
- at -O0, the loop shape 0.8-0.9 / 1.6-2.0 / 3.2-4.1 s at 16,000 / 32,000 / 64,000 loops since `751444e13`
  (1.8-2.2 / 5.6-5.8 / 18.4-20.9 s before it).  The dense shape about 0.6 / 1.9 s at 4,000 / 8,000 locals,
  unchanged by `751444e13` (the sharing gives way to the bitsets there); not profiled;
- IR-gen's VM fault pads: each new binding, an `int` too, still makes a new (empty) pad at the next faulting op
  or call, since a pad's live set covers every binding's slot (kept so the output stayed byte-identical);
  keying it on the releasing bindings alone would share those pads (fewer pads and instruction ids, VM-only
  output changes) -- a choice for later, not a quadratic;
- the general `slices.Append` sweep (check's `byNameReads`, named here on 2026-12-07, keeps its reads in vecs
  since binate `6a84729e5`).
**Re-measured 2026-12-14 (work-1; native aa64, user CPU / peak RSS, a bnc built from binate main `3bd84f131`):** the
first shape above (N copies of a mixing loop) takes 0.18 / 0.23 s at N = 1,600 at -O0 / -O2 (21.8 s at N = 800 when
filed); the loop shape is linear at both levels (-O2 0.51 / 0.98 / 2.09 s at 8,000 / 16,000 / 32,000 loops).  The
dense shape at -O2 was 0.73 / 2.53 / 9.80 s and 1.3 / 3.7 / 6.5 GB at 2,000 / 4,000 / 8,000 locals, nearly all of it
BuildIntervals logging a raw range for each value in each block; binate `28ab0cf20` extends a value's latest range
with one that touches it, which leaves 0.69 / 2.35 / 8.62 s and 143 / 423 / 1,411 MB, the native output
byte-identical (perf programs, the generated shapes and cmd/bnc, -O0 and -O2).  What is left there is the scan
itself: every block's live-out set holds every local, and collectBlockRanges lists each (liveSetIDs, then a push
onto touched) -- about five vec operations per (local, block) pair.  Going below quadratic means building the
intervals from what changes between neighbouring blocks' live sets (an XOR of the bitsets, word by word) and each
block's own defs and uses, not from each block's whole live-out set: a redesign of interval building, against the
configurable limit the user suggested for degenerate inputs (2026-12-10) -- a decision.  At -O0 the dense shape is
0.29 / 0.67 / 2.01 s, three-quarters of it PlanFrame's slot sharing (allocaShare.interference and blockIns: bitset
dataflow over blocks times words, and an n^2 symmetric fill).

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

### asm forward constants: two calls to confirm, two residual notes — 🔴 NEEDS DECISION (2026-12-16, work-2, raised when landing binate `e677de725`)

(1) arm32 where GNU as and clang split on a constant defined after its use (GNU as takes it, clang rejects it:
shift amounts, `mov r0, #K`, `ldrh` / `ldrd` / unprivileged / VFP load and store offsets, `svc`, PKH's and USAT's
shifts): bnas follows GNU as and accepts them, as the AArch64 decision did ("Accept, as GNU as"); the arm32
decision ("as both tools") did not cover splits.  Confirm, or reject them as clang does.

(2) A branch, ADR or literal target read from a constant defined from a later constant, once that one is defined
(`J = K + 4`, `K = 4`, `b J`; ADR, literal loads, CBZ, arm32 `b` alike): clang reads it as a PC offset, GNU as as
an absolute address (`R_AARCH64_JUMP26 *ABS*+0x8`; arm32 `R_ARM_JUMP24 J`).  bnas follows clang, its default rule.
Confirm, or reject it where the tools differ.

Residual, no decision needed unless wanted: (a) a statement held after another's dropped error
(fwdStatementFailed, FwdDropped) that is a constant definition leaves the next pass without the constant, so the
error is reported at a use ("'X' is not a constant defined before this line") rather than at the definition
(arm32 `.uint32 K(GOT_PREL)` / `.zero X` / `X = 4 junk` / `K = ext`: clang reports the junk); (b) a chain of
constants defined in reverse order takes a pass a link (an 800-link chain takes 4.2 s), each pass's name lookups
linear in the constants.

### bnas arm32: a relocation operator on an assembler constant is rejected — 🔴 NEEDS DECISION (2026-12-10, work-1: GNU as rejects it, see the last paragraph; claim released) (found 2026-12-09, work-2, testing bnld's R_ARM_SBREL32)

`.global a` / `a = 0x1234` (or `.set a, 0x1234`) then `.uint32 a(SBREL)` fails in bnas with
"unexpected token after the directive's operands": a constant's use is its value, so the operator
follows a number.  `(TARGET1)`, `(TARGET2)`, `(GOT)` and `(GOTOFF)` fail the same way.  clang 21
writes each operator it was probed with -- SBREL, TARGET1, GOT, TARGET2 -- as a relocation against
the constant's absolute symbol (`R_ARM_SBREL32 asym`, `R_ARM_TARGET1 asym`, `R_ARM_GOT_BREL asym`,
`R_ARM_TARGET2 asym`), and lists a local constant so named as an ABS local (`.set lsym, 0x88` then
`.word lsym(SBREL)`).  Fix: as clang, an operator on a constant names its absolute symbol
(asm.Symbol.Abs) in a relocation, listing a local one; check the other arches' operators on a
constant (x86-64 `@GOTPCREL`, AArch64 `:got:`) against clang the same way.  Until then bnld's tests
of an SBREL32 to an absolute symbol build their object through the assembler API.

Checked 2026-12-10 (work-1, self-drive batch), before any fix: GNU as 2.42 (binate-ci's
arm-linux-gnueabihf-as) rejects every one of these ("junk at end of line"), as it rejects an
absolute symbol before x86-64's `@GOTPCREL` -- which bnas keeps an error, "as GNU as rejects it"
(the close of plan-asm-x64-isa.md's findings, 2026-12-07, claude-todo-done.md).  Against clang 21
for the other arches: on x86-64, `k@GOTPCREL` (in data and `[rip + k@GOTPCREL]`), `k@GOT` and
`call k@PLT` on a constant are relocations against its absolute symbol, ELF and Mach-O (Mach-O
rejects `call k@PLT`, as for any symbol), and bnas rejects each; TestX64PltGotForms pins `x = 16`
before `@PLT` / `@GOT` as an error.  On AArch64 clang relocates `adrp x0, :got:k` against
`*ABS*+0x88` (no symbol), folds `:got_lo12:k` and `:lo12:k` into the instruction (`ldr x0, [x0,
#0x88]`), and Mach-O rejects `k@GOTPAGE`; bnas rejects each, a recorded deliberate difference
(plan-aa64-asm-symbols.md, TestConstDeliberateRejects).  Decision needed: (1) follow clang on
arm32, as this entry's fix says -- drafted, not applied: parseTerminal reads a number constant's
name followed by a data operator as the constant's absolute symbol, which listConstants lists --
leaving x86-64 the GNU as way; (2) keep rejecting, as GNU as and x86-64 do, and move this to done
(bnld's SBREL32 tests keep building their object through the assembler API); or (3) follow clang
on arm32 and x86-64 both, changing the x86-64 record and its test.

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

### bnas rejects a literal-pool operand computed from a label difference, and a constant holding one not fixed at its definition, where clang evaluates them at the pool — ⏸ BACK-BURNERED (2026-12-08, work-3, self-drive batch 3: larger than a batch item, see the notes); was 🔴 OPEN (minor: valid input rejected; found 2026-12-07, temp-4, a review of the literal-pool label-difference change; pre-existing)

clang evaluates a literal-pool operand where the pool is emitted, whatever its form: forward across Mach-O atoms, `ldr
x1, =((_end - _start) >> 2)`, `=((_e - _f) * 2)` and `=((_e - _f) - (_e - _f))` fold to 4, 16 and 0; a constant `x =
_e - _f` defined before `_e`, loaded twice (`ldr x1, =x`), is one shared entry, folded; and arm32's `ldr r0, =(ext -
.)` is an R_ARM_REL32.  bnas evaluates the operand at the load and keeps for the pool only a location minus another
plus a number (AArch64), so it rejects the computed forms ("takes only a number added or subtracted"), the constant at
its definition, and arm32's difference.  (In data clang rejects `.quad (_e - _f) * 2` written before `_e`: this is the
pool's.)  Fix: keep the operand itself in the entry and evaluate it where the pool is emitted, its `.` the load's
location, and a constant's likewise.  Probes (session scratch, not durable): the review's rev_b9/n6, n7, n9, cdef,
cshare and a32x.

Notes (2026-12-08, work-3, back-burnered from self-drive batch 3, no code written): three pieces.  (1) An entry
keeps its operand's text and a label at its load (the `.`), and flushPool (aarch64_pool.bn) re-lexes and evaluates
it there -- parseLevel with p.InPoolOperand, `.` the load's label, errors at the load's line (PoolLines) --
where today an entry holds only sym, neg and val, so only a location minus another plus a number survives to the
pool (emitPoolDifference).  (2) arm32's pool (arm32_pool.bn) takes a difference at all: `ldr r0, =(ext - .)` an
R_ARM_REL32.  (3) A constant holding a difference not fixed at its definition (`x = _e - _f` before `_e`) is
evaluated where it is used, as clang's symbol assignment is; bnas evaluates a constant at its definition (the
ConstPending / ConstFromDiff machinery), and poolConstKey shares an entry by the definition, so this changes how
constants are held.  (1) alone covers the computed forms behind both labels; (3) is what makes the constant forms
work.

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

Through a generic type's method read at a `len` head (found 2026-12-12, work-6, a review of the `len` head change
that resolves a head needing a constraint for its type arguments, not yet landed): `type GA[U Arr]
[len(zero[U]().Items()) + len(GS[U]{}.M())]int8`, `type GS[W Arr] struct { x int }` and `func (s GS[W]) M()
[len(GA[W]{}) - 3]int8 { … }`, read by `type TV [len(GA[A]{})]int8` declared after them, report "cyclic type
definition involving `GA`" at M's `GA[W]{}`, at GA's declaration and at TV's `GA[A]{}` with that change (at M's and
TV's on main); with TV declared first, at M's and GA's (on main at M's and TV's, beside a false `undefined:
Items`).  The change reports a generic type's head cycle at its declaration (resultCycle, from
headGenericReentered), and M's signature reports it at the instance it builds, neither knowing of the other.  With
a generic function in M's place (`func G1[W Arr]() [len(GA[W]{}) - 3]int8`) the cycle is reported once, at GA's
declaration.

Through a generic type whose length takes a layout and needs a constraint (found 2026-12-14, temp-5, a review of the
`len` head change binding the type arguments a length takes the layout of, not yet landed): `type GA[F any, U Arr]
[sizeof(F) * 0 + len(zero[U]().Items()) + len(GB[F, U]{})]int8` with `type GB[X any, W Arr] [len(GA[X, W]{})]int8` is
"cyclic type definition involving `GA`" at GB's `GA[X, W]{}` and "... involving `GB`" at GA's `GB[F, U]{}`, and,
where a constant or a variable reads an instance of either, a third time at that generic's declaration with the
instance's context.  Main reports it once, at GA's declaration: it follows GA over GB's type parameters standing for
themselves and finds the need for U's constraint, which the change skips where a bound type argument names a type
parameter -- such a follow is exponential on chains of generics each reading the next one's instance (16 generics
with a constrained type parameter: 4.6 s of CPU on main, 0.47 s with the change; following wherever a type parameter
is constrained reports this cycle once and takes 3.9 s).  The same cycle over `any` type parameters is reported twice
on main too.  Decided 2026-12-14 (user: "Track it (Recommended)"): this entry's fix, reporting a cycle once, covers
it.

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

Another symptom of (2), found 2027-01-01 (work-7, self-drive batch 3, a regroup change's validation): with `impl
*Crate : G[[4]uint8]` bound, `func h[T any](b *Crate) int` converting b to `*G[[sizeof(T)]uint8]` bound, and `impl
*Crate : Sizer, G[[8]uint8], Namer` parked on Crate.Name, typing `func (b *Crate) Size() int { return h[int64](b) }`
reports "impl *Crate : Sizer, G[[8]uint8], Namer is unresolved (pending: Crate.Name) (in h[int64], instantiated at
...)" rather than parking on `*Crate:G[[8]uint8]`, and the impl still resolves once Crate.Name is declared
(probed with main `c62cd4765`'s checker).  With h parked as well, Size parks on h and all three resolve together
(TestSplitPatternKeyKeepsItsEdge).  A test: that session in check's REPL tests, Size expected to park.

### REPL: a "source" mode, and a prompt declaration taking a loaded file's import name — 🔴 NEEDS DECISION (found 2026-11-27, work-7, the REPL's per-file import scopes, binate `ead38816c`)

Since binate `ead38816c` each file `bni -repl` loads has an import scope of its own, and so does the prompt, which sees
the program's top-level declarations but none of the loaded files' imports.  Two questions for the user:
(1) a "source" mode, which enters a file's imports and declarations as if typed at the prompt (the user, 2026-11-26:
making a file's imports available to the prompt "feels less like loading a file (like bnc and bni do), but more like
"sourcing" a file (as if it were entered at the repl)") -- wanted, and when?
(2) with a loaded file importing `testing`, `var testing int = 3` at the prompt is an ordinary declaration (no
warning), and the file keeps its import; in a program's files `pkg.import.conflict` rejects that pairing, and the
spec says nothing of the REPL.  Keep it accepted, or reject it at the prompt too?

### An interface alias whose target's length reads a variable typed through the alias is a "recursive alias" — 🔴 OPEN (minor: a valid program rejected; found 2026-12-07, work-6, a review's probe; on main at binate `c5da26d17`; pre-existing)

`interface I[T any] { M() [3]int; N(p *([sizeof(T)]uint8)) }`, `interface IA = I[X]`, `var iv *IA`, `type X
struct { b [K]uint8 }` and `const K = 16 + len(iv.M())` is "invalid recursive type alias IA" at IA's declaration;
with the declarations in the reverse order it is "cyclic type definition involving `I`" (both rechecked 2026-12-10
on binate `c5da26d17`).  IA's target, I[X], takes X's size in N's parameter; X's length reads K, and K reads iv,
typed IA, while IA is resolved.  M's result is a [3]int whatever I's type argument is, so K is 19 and X's size 19.
IA reaches itself only through the struct X, the constant K and the variable iv, never through aliases alone, so
the program is valid (spec `type.alias.acyclic`).  The same through a distinct type (`type A = [len([2]U{})]uint8`
before `type U struct { p *A }`) compiles on main (claude-todo-done.md).  Fix: needs design -- an alias being
resolved, reached through a distinct type, a constant or a variable, is not a cycle.  Test: conformance
regressions/alias-through-interface-alias-in-length, expected to fail since binate `c480b4288`.

More forms (2026-12-17, a review of work-3's self-drive batch 7), each reaching itself through a variable and a
struct, never through aliases alone.  `type A0 = [3 + len(B.G3())]int`, `type Box[X any] struct { a [1 +
len(A0{})]X }`, `var B Box[int]` and `func (b Box[X]) G3() [1]X` is a false "invalid recursive type alias A0" in the
8 of 24 declaration orders where G3 precedes A0 and B is not first (with batch 7's fix for the IR-gen panic, the
other 16 print `4 5`); in every order with a method `G1() [len(B.G3())]X` declared first; and in some orders with
A0 reached through another alias (`type A0 = A1`), a distinct type (`type A0 = N`), or GI[A0] / GIA[A0].  Without
generics, `type A0 = [len(A1{})]int8` and `type A1 = [3 + len(B.G3())]int8` with B of a struct type whose field
takes A0's length is a false "invalid recursive type alias A1" in 30 of 120 orders (the batch's tree before and
after the fix alike).  Test: conformance regressions/generic-alias-length-reads-instance-method-box-first, expected
to fail since binate `d79c59918`.

### A `.bni` still reports more errors than its `.bn` twin: a constraint head in a generic's result, two constant cycles as the package's own check reads them, a failed interface alias, a selector on no package and `len` of a string constant — 🔴 OPEN (minor: extra errors after the right one; what is left of "A `.bni` constant reading a variable whose type names the constant is reported otherwise than in a `.bn`" (claude-todo-done.md); rechecked 2026-12-18, temp-5, with a bnc built from main `daed5e5e4`; the struct read by its own constant done 2026-12-21, binate `a5f32f8ea`; a name that is no value read as a constant's value done 2026-12-22, binate `fcb53e48f`, `5086c9538`, `a005e5606`, see claude-todo-done.md)

Each against its `.bn` twin, which reports the first error alone:
- With `interface Arr { Items() [3]int }`, A implementing it, `func zero[U any]() U`, `var V [len(G0[A]())]int8`
  and `func G0[T Arr]() [len(GA[T]{})]int8 { ... }`: `type GA[U Arr] [len(zero[U]().Items()) + len(G0[A]())]int8`
  is "result type cycle involving `G0`", then "undefined: G0", GA's cycle and a length error; `type GA[U Arr] [3 +
  len(G0[A]())]int8` the cycle, GA's cycle and a length error.
  Traced (2026-12-21, work-1) as far as the importer's load of the `.bni`, after the result cycle: how a `.bni` type
  still being built answers `len` there.
- In a whole build of an importer, with `type N struct { v int64; p *Box[X] }`, `type Box[T any] struct { a
  [sizeof(T)]uint8 }`, `type T2 struct { d [J]uint8 }` and `type X struct { b [K]uint8 }`: `const J = 16 + K`
  with `const K = J` reports J's cycle besides K's, and `var V [K]uint8`, `type T1 struct { c [sizeof(N)]uint8
  }` with `const K = cast(int, sizeof(T1)) + cast(int, sizeof(T2))` T2's cycle besides K's.  The importer's
  build of the `.bni` reports each once (TestBniLenHeadCycleReportedOnce, check); the extra one comes from
  the package's own check of its `.bni` (traced for the first).
  Traced further (2026-12-21, work-1): the importer's load and the package's own check both find the one cycle but
  report it under different names, so the deduplication by position and message keeps both; how each picks the name
  is not traced.
- A failed interface alias read as a value: `const N = IA + 1` and `type D [N]int8` before `interface IA = Nope`
  report "IA is an interface, not a value" and "IA is a type, not a value" at one position, besides "undefined:
  Nope" (found 2026-12-21 by a review of work-1's self-drive batch 29; pre-existing; checked 2026-12-22 with a bnc
  built from binate main `a005e5606`): N is evaluated twice in the `.bni`'s build, first from D's length before IA
  is bound, reporting the declaration's kind, then after IA's failed resolution, which binds it as a type over the
  error type (bni_scope_iface.bn, `defineType(..., types.TypError())`), and the reports, deduplicated by position
  and message, keep both.  The `.bn` twin says "interface" with N declared first and "type" with IA first, one error
  each.  Fix: bind a failed interface alias so that a value read reports the declaration's kind, in both orders.
- A selector on a type, a constant or an interface alias as a constant's value: `type T struct { X int }` with
  `const N = T.X + 1`, `const K = 3` with `K.X + 1`, or `interface IA = I` with `IA.X + 1`, each with
  `type D [N]int8`, report "the initializer of constant `N` is not a constant expression" besides the selector's own
  error ("undefined: X", "cannot access field on this type", "IA is an interface, not a value"), which the `.bn`
  twin reports alone (found 2026-12-21 by the same review; pre-existing; checked as above): checkConstInitConstant
  reports the operand as no constant, as reportBniNotAValue reports nothing for a selector whose qualifier is no
  package.
- `len` of a string constant: `const S = "abc"`, `const N = len(S)` and `type D [N]int8` report "len argument must
  be slice or array" at S's read besides the `.bn` twin's two errors ("const `S` requires a scalar type" and N's
  "not a constant expression"); an interface-only load (no `.bn` files) reports the same three (found 2026-12-21 by
  the same review; checked as above; before binate `a005e5606` the extra error was at D's length).  Cause not
  traced.

Fix: to trace, per form; a unit test per form against its `.bn` twin.

### `len` of a call of a method expression whose method's signature reads the length is "undefined: M" or a cycle: `const N = len(A.M(S{}, Z))`, `type A = S`, `func (s S) M(x [N]int8) [4]int8` — 🔴 OPEN (found 2026-12-31, work-7, the second review of self-drive batch 2; pre-existing, main the same)

With `type S struct { v int8 }`, `func (s S) M(x [N]int8) [4]int8 { var r [4]int8; return r }`, `const N =
len(A.M(S{}, Z))`, `var Z [4]int8` and `type A = S`, N needs only M's result type (spec decl.const.acyclic): the
program is valid and N is 4.  In a `.bn` it is "undefined: M" whenever M is declared before N and A after N (as
`len(A.M)` was before binate `4f3925b69` resolved a pending alias in a method expression); in a `.bni` it is
"constant definition cycle involving `N`" in every order -- `len(S.M(S{}, Z))` and `len(S{}.M(Z))` too -- where
`len(F(Z))` and `len(W.M(Z))`, W a package variable, are 4.  Cause: unknown -- a guess: a call of a method
expression, or of a composite literal's method, does not take the callee's result alone, as a function's call or a
variable's method call does, and the `.bn`'s alias form goes through the call's path, which resolves no pending
alias.  Fix: unknown until traced.  Test: each form in every order, `.bn` and `.bni`, N = 4.

### The wording for a bare generic used as a value depends on where the generic is declared — 🔴 OPEN, NEEDS DECISION (minor: one mistake, two wordings; found 2026-12-07, work-7, review of the bare qualified generic fix)

Used with no type arguments as a value, a generic the program itself declares (`x := Box`), or one of a package
with no .bni (`x := nb.Box`), is "Box is a type, not a value" ("G is an interface, not a value"); one a
package's .bni declares (`x := wb.Box`, since the bare qualified generic fix) and an expose's marker (`fw.Box`,
conformance 1053_expose_generic_value_reject) are "generic type used without type arguments" ("generic interface
..."), as every kind is in a type position.  Decision: which wording a bare generic used as a value gets.  Either
fix is small: the `member == nil` and marker branches of checkSelectorExpr (check/check_expr_access.bn), or
notAValue for a generic's placeholder; the chosen wording's tests (1053, TestCheckBareQualifiedGenericBniRejected,
TestCheckBareExposedGenericIfaceKind, or the notAValue ones) then cover all four.

### A `.bni`'s `len` operand with no head calling a function or method not defined yet, or being defined, is rejected: `func g(x *([K]int8)) R` with `const K = len(g(nil).arr)` is "undefined: g" — 🟡 IN PROGRESS (claimed 2027-01-02, work-7/session ff6d76c5, self-drive batch 3: the type-writes entry below needs it) (a valid program rejected; found 2027-01-02, work-7, validating the type-writes fix; bnc-0.0.17 the same)

In a `.bni`, with `func g(x *([K]int8)) R`, `const K = len(g(nil).arr)` and `type R struct { arr [3]int }`, every
order is "undefined: g" at K's `g`, with bnc-0.0.17 and with the batch's compiler before the type-writes fix; the same
three in a `.bn` compile (K is 3) in every order.  K's operand has no head (a field selected on a call), so it needs
g's result type alone (spec decl.var.type-acyclic), and g's signature is being defined -- its parameter type reads K
-- when the operand is checked.  The batch types such a call by its callee's result alone and queues the operand's
full check until the signature is defined (beginByResult, funcCallByResult; binate `af393318d`); a `.bni`'s own
declarations check it in full at once (lenOperandType, outside lenChecksQueue), where the `.bni`'s FuncsDefining
leaves g undefined.  Fix: as the batch does -- a call of the `.bni`'s function whose signature is being defined typed
by its result alone, the operand's full check queued to the build's end (queueBniLenCheck, drainBniLenChecks).  Tests:
the form in every order in a `.bni`, as a check unit test, and with a method.

A function not defined yet, or a method, is defined in full, its parameter types reading the declaration being
resolved: `var V [len(g(nil).arr)]int8` with `func g(x *([len(V)]int8)) R` is "undefined: g" in 3 of 6 orders and
"variable type cycle involving `V`" in the other 3, and `const K = len(R{}.m(nil).arr)` with `func (r R) m(x
*([K]int8)) R` is "constant definition cycle involving `K`" in all 6 (a compiler built before the type-writes fix the
same); the `.bn` forms compile in every order.  The fix covers them as the batch's does (funcCallByResult,
methodCallByResult): a function or method of the `.bni` not defined yet or being defined (bniFuncNotDefined,
bniMethodNotDefined).

The type-writes fix reaches it in another way: with `type U [len(g(nil).arr)]int8` and `const K = len(h(cast(*U,
nil)).arr)` in a `.bni`, K's operand writes U, which K needs, and collecting U while g's signature is being defined
checks U's length, calling g -- "undefined: g" in 60 of its 120 orders, where the compiler before that fix compiles
all 120.

### A type whose `len` operand with no head writes the type itself is accepted: `type U [len(g(U{}).arr)]int8` — 🔴 NEEDS DECISION (2027-01-02, work-7 self-drive batch 3: (a) built, reviewed and archived -- it rejects valid programs, and its review rounds share one root, see the last paragraph), decided 2026-12-31: (a), track what a type needs; was NEEDS DECISION, back-burnered 2026-12-30 (work-7 self-drive batch 2: a fix judging a type written while it is being built as one the operand needs rejected valid programs, see "A fix was tried" below) (found 2026-12-28, work-6, review of finding 3's by-result arguments)

`type U [len(g(U{}).arr)]int8` (with `func g(x U) R`, `type R struct { arr [3]int }`) and `type T
[len(f(func() int { var t T; _ = t; return 0 }).arr)]int8` (with `func f(fn @func() int) R`) compile, U and T
`[3]int8`.  By decl.var.type-acyclic the value of `len(e)` for an e spelling no type at its head needs, throughout
e (a function literal's body included), each type written in it, so each length needs its own type, which then
has no value (type.array.form) -- an error, as the constant form is: `const K = len(f(func() int { var a [K]int;
_ = a; return 0 }).arr)` is "constant definition cycle involving `K`", the spec's own example (decl.const.acyclic).
Not traced: the type's length check does not count the types written in its headless operand as reads of the type
being resolved.  Same on main's checker (049107a83).  Fix: count them, as the constant's check does for the
constant form (where, not traced); error tests of both forms.  Test: conformance spec/09
308_err_len_operand_writes_own_type (`.xfail.all`, binate `2a5c944e6`).

A fix was tried and archived, not landed (binate `44266e6a3`, local branch archive/20261230-len-operand-writes-type,
with check unit tests, and conformance 309 for the next entry's instance forms): while a `len` operand with no head
type, a constant's `len` or a variable's initializer with no head was checked, it logged each named type written in
it (typeNamed), collected one of the batch not collected yet, and once the expression was checked reported the cycle
of a type written that was still being built (typeBeingBuilt).  A review found that being built is not being
needed: the checker evaluates more during a type's build than the type needs, and nothing records which.  (1) A
type being collected builds a generic's instance it holds behind a pointer, slice or function value at once: `type
T struct { p *Box[int] }`, `type Box[X any] struct { a [len(V)]int8 }`, `var V = h(func() int { var t T; _ = t;
return 0 }).arr` was a false "variable type cycle involving `V`" -- Box[int]'s length checks V on demand while T is
still being collected, though T needs nothing of Box[int] (type.named.value-acyclic); a constant K for that length,
its `len` writing T, likewise.  (2) In a `.bni` a headless operand is checked in full, resolving a called function's
parameter types: `type U [len(g(nil).arr)]int8`, `func g(x *([K]int8)) R`, `const K = len(h(cast(*U, nil)).arr)`
was a false cycle of U at K's write -- K is evaluated while U is resolved, though U needs only g's result (the `.bn`
twin compiles).  (3) An alias of an unnamed type holding the type (`type AA = [2]U`, `type PU = *U`) was not
followed to U, so the cycle was missed when the alias was resolved first, and reported at the alias's declaration
when the operand resolved it on demand (the pending alias's resolution, startAlias, does not leave the expression's
log).  Options: (a) track what a type needs -- a mark where the checker starts work the types being built do not
need (an instance built behind an indirection, a call's parameter types, ...), a written type judged only if its
build began after the innermost mark -- with aliases followed to the named types their targets write, and writes
counted only within the expression's own text; (b) judge only a type whose own array length is being evaluated,
with no instance or on-demand build between it and the operand -- meant for the entry's two forms; it would leave
accepted the cycles through a constant, a variable or a by-value instance (not built nor probed); (c) leave the
forms accepted.

Decided 2026-12-31 (user: "7: (a)"): (a) -- track what a type being built needs, as the option above
describes; the archived fix's three false cycles and the entry's two forms are its first tests.

A form through another type, found 2026-12-31 (work-7, probing entry "Two member-read sites of another package's
generic's body"), whose acceptance depends on the order: with `type S struct { a [sizeof(X)]uint8 }`, `func (s S)
h(x int) [3]int` and `type X struct { b [len(S{}.h(1))]uint8 }` (a method of a composite literal, which spells no
type at its head, so X's length needs S, written in it), main (binate `39c8c3d2a`) compiles the program in the 3
orders with S before X, X.b a `[3]uint8`, and reports "cyclic type definition involving `X`" in the 3 with X before
S.  As the first paragraph reads the spec, X's length needs S, whose a needs X's size: a cycle in every order.  With
a generic's instance in S's place (`type G[U any] struct { a [sizeof(U)]uint8 }`, `len(G[X]{}.h(1))`) every order
compiles.  A field read in the method call's place (`len(S{}.f)`, S with a field `f [3]int8`) is a cycle in both
orders.  The fix decided above is to cover these forms too.

(a) was built in self-drive batch 3 and archived, not landed (local branch
archive/20270102-type-writes-judged-by-need, its top commit "check: a type an expression with no head writes, judged
by what's needed", with check and repl tests and conformance for the next entry's forms): each named type written in
such an expression logged (noteTypeWritten), one of the batch not collected yet collected on the spot, and a written
type still being built judged needed when its build began after the innermost mark of work the types being built do
not need -- a generic's declaration resolved with its type parameters abstract, and an instance built behind a
pointer, slice, function value or type argument (a count of the indirections around the type being resolved) --, a
mark's work waiting when it writes a type built before it.  It caught the first paragraph's two forms, the forms
through a constant or a variable, and the S / X form above, in every order.  A review (2027-01-02) found three false
cycles of valid programs its parent compiles in every order in a `.bn` (and, the review reports, at the prompt), from
work no mark covered (fv is `var fv @func(@func() int) [3]int8`, V `var V = fv(func() int { var t T; _ = t; return 0
})`, Box `type Box[X any] struct { a [len(V)]int8 }`): (1) `type T struct { p *Wrap[int] }` with `type Wrap[X any]
struct { b Box[X] }` is "variable type cycle involving `V`" in all 120 orders, in a `.bni` too -- as the review reads
it (not traced), Box[int], held by value in the side work of building Wrap[int], waits on T's write and, built again
after the wait, is no longer marked; (2) `type T struct { p *AB }` with `type AB = Box[int]` is rejected in all 120
(a variable type cycle with T first, "needed while the package's types are collected" with AB first) -- as the review
reads it, T's read ahead of its names resolves AB outside the `*`, and an alias's target cannot tell how the alias is
held; (3) the collection on the spot itself: `type T struct { p AP }` with `type AP = *Box[int]` and Box's length a
constant K whose operand writes T is "invalid recursive type alias AP" in the 60 of 120 orders with AP first.  And an
instance is built once, in the context that first reaches it, so the marks decide by order: with `type T struct { b
Box[int] }` beside `type S struct { p *Box[int] }` the cycle is found only in the 60 of 120 orders with T first, and
`type T struct { p *Box[int]; b Box[int] }` is accepted in all 24 orders (with the fields swapped, a cycle in all
24).  Still accepted too: a type held by value through a type argument (`w Wrap[Box[int]]` or `w Wrap[B]`, with `type
Wrap[X any] struct { x X }` and `type B [len(V)]int8`, all 120) or a plain one (`b B`, `[2]B`, all 24); an interface
written (`interface T { m() [len(V)]int8 }`, V's literal holding `var p *T`, all 6: only named types were logged);
and a type named in a method expression (`_ = T.m` in the operand of T's own length, all 6), not resolved through
typeNamed.

The shared root of this review's findings and batch 2's: being built is not being needed, and no set of marks makes
it so.  The checker builds more than a type needs, each path of that work needing a mark of its own (each round found
more), and it builds each type once, in whatever context reaches it first, so the first build decides for every later
reader.  Options: (a) keep the marks and cover the three paths (a build keeps its mark across its wait, an alias's
target is resolved in the indirection its holder holds it in, the collection on the spot goes or is marked) -- the
order dependence stays, and further paths are likely; (b) judge from the declarations, not from the build state: once
the expression is checked, walk each type it wrote -- the array lengths written in its own declaration, at any depth,
then each type it holds by value (type.named.value-acyclic's walk: fields, array elements, an alias's or `readonly`'s
target, a distinct type's underlying type, an instance's with its type arguments substituted), the same way -- and
report a cycle where the walk reaches a length whose value is being evaluated now (on the stack of lengths in
evaluation).  No marks, no indirection count, no waits, no collection on the spot; the walk reads declarations, so
the order would not matter, and it would take in the type-argument, plain-type and interface forms, the
method-expression form once its T is logged, and the next entry's instance forms.  It reads "a type depends on each
variable ... an array length written within it needs" (decl.var.type-acyclic) as also the lengths of the types it
holds by value, which "track what a type needs" chose; the spec's sentence would say so.  (c) leave the forms
accepted.  Recommended: (b).

### A variable or constant whose expression with no head writes an instance of a generic whose field length reads it back is accepted, as is a generic whose field length's `len` operand writes its own instance — 🔴 OPEN (found 2026-12-30, work-7, self-drive batch 2, fixing the entry before this one; pre-existing)

`type Box[T any] struct { a [len(V)]int8 }` with `var V = h(Box[int]{}).arr` (`func h(x Box[int]) R`), `type Crate[T
any] struct { a [K]int8 }` with `const K = len(f(func() int { var c Crate[int]; _ = c; return 0 }).arr)`, and `type
Tote[T any] struct { a [len(f(func() int { var t Tote[T]; _ = t; return 0 }).arr)]int8 }` all compile.  By
decl.var.type-acyclic and decl.const.acyclic each of these expressions needs, throughout it, each type written in it
-- the instance among them, whose layout needs the length, which needs the variable or the constant: three cycles.
The fix tried for the entry before this one (archived, not landed: see there) judged the types written in such an
expression with typeBeingBuilt while the package's types were collected; it caught the package's own types, and
these instance forms stayed accepted whether or not the writes of instances were logged.  Not traced further: where
the instance's build reads the variable or the constant, and why the generic's own check does not find Tote's length
needing Tote.  The generic head forms (`type Box[T any] struct { a [len(Box[T]{}.a)]int8 }`) are reported.  Fix: not
known yet; it waits on the entry before this one's decision.  Test: conformance spec/09
309_err_len_operand_writes_instance (`.xfail.all`) is in that archived fix; add it with whichever fix lands, under
another number (309 is 309_len_var_field_named_array_built_first on main since binate `9ea25eed5`); the
batch-3 fix's archive holds it as 310_err_len_operand_writes_instance, and 310 is
310_len_var_generic_iface_other_method_first on main since binate `fc3b7a8e1`.

Also missed, in some orders only, with the batch-3 fix of the entry before this one (archived since; found
2027-01-02, work-7, probing it): `const K = len(h2(cast(*T, nil)).arr)`, `type T struct { a [len(h(cast(*Box[int],
nil)).arr)]int8 }` and `type Box[X any] struct { a [K]int8 }`, with `h(p *Box[int]) R` and `h2(p *T) R` (`R` a
`struct { arr [3]int }`), is a cycle in 60 of its 120 orders and accepted in the rest (Box, K, h / h2, T, R is one);
the same through `*Ptr2[int]` (`type Ptr2[X any] struct { b Box[X] }`) in 360 of 720, in a `.bn` and in a `.bni`.
Written through a plain type instead (`*S` with `type S struct { b Box[int] }`) it is a cycle in all 720: the
instance written is what goes unjudged, as above.

A plain type written in a generic's declaration goes unjudged too, read through an instance, with that fix (found
the same day): `type T struct { x [len(Crate[int]{}.m())]int8 }` with `type Crate[X any] struct { z int }` and `func (c
Crate[X]) m() [len(fv(func() int { var t T; _ = t; return 0 }))]int8` is accepted in all 24 orders, while the
same with a plain `type C struct { z int }` and `func (c C) m() ...` is a cycle in every order, in a `.bn` and in a
`.bni`.  Not traced: whether, as the guess goes, a generic's declaration is checked once (abstractly, or per
instance with its lengths stamped), so what its expressions write is never judged where an instance's use needs it.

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

### A chain of variables each typed by the next's initializer (`var W1 = W0`) is checked in time quadratic in its length — 🔴 OPEN (found 2026-12-30 by a review of temp-5's `len` gate change; pre-existing: main at 5fabaf63c does the same)

A program declaring `var W8000 = W7999`, `var W7999 = W7998`, ... `var W0 = T{}`, in that order, with nothing
else reading them but `main`, takes 1.55 s of user time to compile, and 0.46 s with 4,000 links (gen1 of main at
5fabaf63c, and of temp-5's change on 39c8c3d2a alike); the review measured about 14 s for 16,000.  The `len` gate
change adds no more than a walk of the chain per batch.  Cause: not traced -- each link checked or read ahead
over the links after it, on the by-name walk (pushInferredReadFrom) or the variables' check, is the likely place.
Fix: find the step that walks the rest of the chain at each link, and make the check linear.  Generator: the
session scratchpad's b14/c355/gen0.py (not durable): `python3 gen0.py 8000`.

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
  Re-measured 2026-12-10 (native aa64 -O2): the "one other use" loads were 3,630 managed-slices passed on as raw
  slices, read in place since binate `dd326860b`; 423 are left (a call or a store before a view's last
  consumer).  A diagnostic build counted why the copied loads read only by extracts stay copied: 1,654 have a
  use in another block, and the rest stop at an op between the load and a use -- a store 853, OP_REFINC 583, an
  aggregate OP_CONST_NIL 250, OP_REFDEC 35, a call 34, OP_FUNC_HANDLE 31, 10 others.  Next lead, to check: an
  OP_REFINC writes only its allocation's reference count, which no load of a value reads, so inplace's own check
  could let one through (iropt.OpWritesNothing, which other passes share, stays a strict list).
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
**The OP_REFINC lead, checked 2026-12-14 (work-1): unsound as stated.**  An OP_REFINC writes its allocation's
reference count, at a fixed negative offset from the payload (spec type.layout.header), and a raw pointer may read
that word: a struct load from the header of an object whose first payload word points to the object itself reads the
count, then the pointer, and an OP_REFINC of that pointer before the load's use would change what an in-place read
sees.  Letting OP_REFINC through needs a proof that the load's source cannot cover a header (none for a raw pointer)
or a rule that a program reading a managed allocation's header is undefined (spec ch. 18 says nothing of it) -- a
language decision.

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

### Cross-mode slices of interface values: latent gaps around substituteSliceIfaceArgs — ⏸ BACK-BURNERED (2026-12-10, work-1 self-drive batch: see the last paragraph); was 🟡 IN PROGRESS (claimed 2026-11-21, work-1; user: "can you take on the low-priority work") 🟢 LOW (none reachable from the stdlib; found 2026-11-16, work-1, review of the argIsSliceOfRawIface fix)

Only a raw slice of raw interface values passed directly as an argument (a `...*any` / `...*I` pack or spread) has its
elements translated for a native callee.  Not translated: a slice of MANAGED interface values (`*[]@I`;
argIsSliceOfRawIface excludes it, though its elements are two words like a raw one's, so the same translation would
serve -- no library variadic takes one); a `*[]*I` nested in a by-value aggregate argument, or returned from a VM
function to native code (collectIfaceVtOffsets does not descend into slices).  The translation copies the backing when an
element carries a VM index, so a native callee that writes an element of such a spread does not write the caller's
(`func.variadic.spread` forwards the slice, no copy) -- in all three dispatchers (the extern, func-value and native
interface-method ones).

Back-burnered 2026-12-10 (work-1 self-drive batch): each part needs a decision before code.  The lost writes need
the copy written back after the call, which maps a native vtable word the callee stored back to a VM index (one
substituteSliceIfaceArgs built) or keeps it native, and says whether a callee may write the elements at all.  A
slice of managed interface values cannot take the raw translation as it is: a callee assigning an element through
the copy releases a reference the caller's backing still holds, so the elements' ownership across the copy must be
settled first.  A slice nested in a by-value aggregate, or returned to native code, needs the aggregate image
copied with its slice headers pointed at translated backings.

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

### Demangle's depth is bounded only by the stack: its parser recurses once per nesting level, and a back-reference chain's nodes are released recursively — 🟡 IN PROGRESS (claimed 2026-12-29, work-1, to take on once the back-reference mangling lands; user: "file it, then take it on after landing"); was 🔴 OPEN (minor: a crash on input no compiler writes; found 2026-12-29, a review of work-1's back-reference mangling; the parser's part pre-existing)

mangle.Demangle reads a TypeArg recursively (lpReadTypeArg, as lpSkipTypeArg did before the back-reference mangling),
so a symbol nesting about 8,500 pointers overflows the stack, before that change and after it alike.  With
back-references a list can also be shallow text and a deep graph: the canonical `[int, *int, **int, ...]` (`N0_3_int
pB0_ pB1_ ...`) of about 47,800 arguments demangles, and releasing its DemangledName.ArgNodes then recurses once per
argument and overflows the stack (SIGSEGV; 47,500 survive), as the review measured.  Only compiler-made vtable names
are demangled today (the VM's interface upcast, vm_exec_iface_upcast.bn), so neither is reached in practice.  Fix:
read TypeArgs from a work list, and bound the depth of the graph Demangle returns (failing past it), so neither the
parse nor the release recurses without bound.  Test: each input above, rejected, with no crash.

Written (2026-12-30, work-1; "mangle: bound the depth of a TypeArg Demangle reads", validated, not landed): Demangle
reads no TypeArg deeper than 1,024 levels (parser.MaxTypeNesting), checked on the text's nesting and on the graph's
depth.  Its review found the premise -- no name the compiler writes is deeper -- false: the checker does not bound
the types it forms (the done entry "The checker bounds the nesting depth only of declared types and types as
written"), so it lands after that entry's fix (user: "Checker first (Recommended)"), which landed as binate
`ef52e03eb`, and after the fix of the entry "A type past the depth limit is reported at each layout read" (user:
"Next commit (Recommended)").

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

### fmt Printf — residual verb/flag gaps + an inert latent edge — 🟡 OPEN

Printf/Sprintf/Fprintf are complete for the common path — the verb-directed core,
width/precision/flags, `#`/string-hex/`*`/`%q`, and custom `lang.Stringer`
formatting all landed (see the done log). What's left: small verb/flag gaps (below),
plus an inert latent edge carried over from the struct-reflection layer.

Struct/default reflection (`%v`/`%+v` of an aggregate without a `String()`) is also
complete (per-phase summary in `claude-todo-done.md`). One genuinely-inert deferred
edge remains from it — confirmed unreachable in an adversarial review, so
nothing renders wrong today; tracked only so it isn't forgotten:
- A `readonly`-bearing anon-struct FIELD's assert-identity would use the stripped
  form (`mergeQualifiedReadonly` doesn't recurse struct fields).  Inert because
  anon-struct assert TARGETS are parser-rejected, so anon-struct record identity is
  used only for fmt rendering, where `readonly @[]char` and `@[]char` render alike.

Still deferred (small verb/flag gaps — all render as visible error verbs /
documented divergences, never silently):

- **A flag or a width on an aggregate's elements** is not applied: Go's `% v` of a struct
  holding `[]int{1, -2}` and 3 is `{[ 1 -2]  3}`, here `{[1 -2] 3}`, and a width pads the
  whole aggregate, where Go pads each element.  Documented in fmt.bni.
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

### bnas x86-64: a call or jmp through the GOT behind a prefix gets REX_GOTPCRELX or GOTPCREL, not clang's GOTPCRELX — 🔴 NEEDS DECISION (2026-12-11, work-1 self-drive batch: GNU as writes what bnas does; see the last paragraph) (found 2026-12-10, work-2, assembling TLS stage 7's general-dynamic sequences)

clang writes R_X86_64_GOTPCRELX for every `call` / `jmp qword ptr [rip + f@GOTPCREL]` (ff 15 / ff 25),
whatever its prefixes; bnas writes REX_GOTPCRELX when a REX prefix comes first (`rex64 call`, `rex64
jmp`: 48 ff 15 / 48 ff 25) and plain GOTPCREL when a 66 does (`data16 call`, and the general-dynamic
sequence's `data16 rex64 call [rip + __tls_get_addr@GOTPCREL]`, 66 48 ff 15).  Probed 2026-12-10 against
clang 21's integrated assembler on the same Intel source.  REX_GOTPCRELX names a REX-prefixed MOV, TEST or
binary operation a linker may rewrite with the REX; on a call it misleads a linker's relaxation, and
GOTPCREL forbids the relaxation lld and GNU ld make of a call (both still take GOTPCREL after a TLSGD).
Fix: write GOTPCRELX for a call or jmp through the GOT whatever its prefixes, as clang does.

Looked at 2026-12-11 (work-1, self-drive batch; claim released, no code written): bnas writes what GNU as
does, and clang differs.  Probed against GNU as 2.46 (x86_64-linux-gnu) and clang 22 (Homebrew, -target
x86_64-linux-gnu) on the same Intel source, with bnas's choice beside them:
- `call` / `jmp qword ptr [rip + f@GOTPCREL]` (ff 15 / ff 25): GOTPCRELX in all three.
- `rex64 call` / `rex64 jmp` (48 ff 15 / 48 ff 25): GNU as and bnas REX_GOTPCRELX, clang GOTPCRELX.
- `data16 call` (66 ff 15) and `data16 rex64 call [rip + __tls_get_addr@GOTPCREL]` (66 48 ff 15): GNU as and
  bnas GOTPCREL, clang GOTPCRELX.
- `{rex} call` (40 ff 15): REX_GOTPCRELX in all three.
- `rex64 mov eax, dword ptr [rip + f@GOTPCREL]` (48 8b 05, a 64-bit load): GNU as and bnas REX_GOTPCRELX,
  clang GOTPCRELX.
Each links correctly either way: GOTPCREL only forbids a relaxation, both bnld's general-dynamic rewrite
(tls_gd_x64.bn) and lld / GNU ld take GOTPCREL or GOTPCRELX on the call, and GNU ld 2.46 and lld 22 both
relax GNU as's `rex64 call` / `rex64 jmp` with REX_GOTPCRELX into `48 67 e8 rel32` (the REX ignored before
the 67) and `48 e9 rel32 90` (probed, a static link with f local).  So this is a
difference from clang, not wrong output.  jumpMem's comment (asm/x64/x64_branch.bn) and gotRelax's
(x64_rip.bn) say clang marks a call after `rex64` REX_GOTPCRELX, which is not so.  Options: (a) keep GNU as's
kinds and correct the two comments (recommended: both are correct, and GNU as's kind names the REX the bytes
hold); (b) follow clang: GOTPCRELX for a call or jmp after `rex64` or `data16`, and for `rex64 mov eax`;
REX_GOTPCRELX only with `{rex}`.

## bnld (self-hosted linker)

### bnld: no dynamic arm32 link — 🔴 OPEN (split 2026-12-09 from "no arm32 Linux target on the command line, and no dynamic arm32 link", whose (a), a static linux-arm32 target, landed as binate `cf64daca5`; decided 2026-12-08, user: "go with your recs, I guess": (b) as its own work, open once (a) lands) (found 2026-12-08, work-2, TLS stage 5)

`bnld -target linux-arm32` links statically only (`-dynamic` with it is an error), as `LinkDynElf` links
aarch64 and x86-64 only.  A dynamic arm32 link needs an ELF32 dynamic writer (emit_dynelf.bn writes
ELFCLASS64 only), arm32's PLT and GOT, R_ARM_JUMP_SLOT / R_ARM_GLOB_DAT, TLS_TPOFF32 for the TLS series'
stage 6, and a library search that finds arm32's libraries: `DefaultLibDirs` (libsearch.bn) names the
x86_64-linux-gnu multiarch directories for every machine but aarch64 (arm32's are arm-linux-gnueabihf),
and `elfMachineOf` reads only ELF64 files, so the search skips every arm32 library.

### bnld arm32: an attribute tag AAELF32 does not define is taken, as lld takes it; GNU ld rejects one below 64 — 🔴 NEEDS DECISION (found 2026-12-09, work-2, review of the arm32 e_flags change)

bnld's build-attribute reader (pkg/binate/link/parse_elf_armattr.bn) skips an attribute whose tag
AAELF32 does not define, reading its value by the tag's parity (an odd tag past 32 a string, any other a
number), as lld does without a word.  AAELF32 says tags 0-63 (and any tag that is one of those mod 128)
carry what a consumer must understand, and that a tool meeting an unknown one should stop.  Probed
2026-12-09: lld 21 links an object with tag 40, 41, 71 or 126 silently; GNU ld 2.46 fails the link on 40,
41, 53 and 63 ("unknown mandatory EABI object attribute N") and warns of 71 and 126 ("unknown EABI
object attribute N").  (bnld rejects tags below 4 already, as malformed; a tag past 127 was not
probed.)  Options: (a) keep lld's reading; (b) GNU ld's: an undefined tag in 0-63 (mod 128) makes its
object one that cannot be linked, from a list of AAELF32's tags in the reader; (c) (b), and refuse
64-127 too, where GNU ld only warns.  Recommendation: (b) -- lld lacks the check the ABI asks for, and
GNU ld's is that check.

### bnld: an x86-64 or aarch64 ELF image loads at 0x3FF000, a page below its base; lld's loads at 0x200000, GNU ld's at 0x400000 — 🔴 NEEDS DECISION (found 2026-12-09, work-2, validating the linux-arm32 target)

bnld's ELF writers (link's emit_elf.bn writeElfFromSegments, emit_dynelf.bn) map the ELF headers in the
page below a link's first section, and the drivers hand x86-64 and aarch64 links 0x400000 as that
section's address: cmd/bnld's defaultBase ("the default load base", static and dynamic) and bnc's
in-process dynamic link (cmd/bnc/bnld_link.bn).  So the image -- its first PT_LOAD, holding the
headers -- loads at 0x3FF000 (measured 2026-12-09 for an arm32 link given 0x400000; the x86-64 and
aarch64 links go through the same writers).  Probed 2026-12-09: lld 21's static image loads at
0x200000 on both, its first section after the headers in that page (x86-64's .text at 0x20115c,
aarch64's at 0x21015c); GNU ld 2.46's aarch64 image loads at 0x400000 (.text at 0x4000b0); GNU ld's
x86-64 was not probed (binate-ci-26 has no x86-64 GNU ld).  bnld's linux-arm32 target (not yet
landed) gives its sections 0x11000, so its image loads at 0x10000, both linkers' arm32 base, as the
Mach-O target's base (0x100004000) leaves room for its header segment.  Options: (a) lld's base:
images at 0x200000, sections from 0x201000; (b) GNU ld's: images at 0x400000, sections from
0x401000; (c) keep 0x3FF000.  (a) and (b) move every hosted ELF link's addresses
(e2e/bnld-staticelf.sh's entry check pins 0x400000).  Recommendation: (a) -- bnld follows lld where
lld has the form.

### bnld: a gap of 4 KiB between sections starts a new ELF segment; lld never splits there, GNU ld past 64 KiB — 🔴 NEEDS DECISION (found 2026-12-09, work-2, probing lld's R_ARM_SBREL32 static bases)

bnld's deriveSegments (link's emit_seg.bn) starts a new PT_LOAD when a section begins a page
(linkPageSize, 4 KiB) or more past the end of the segment before it, even with the same flags and
VMA-LMA delta.  Probed 2026-12-09 (arm32, a script placing `.text` at 0x8000 and an executable
`.text2` after a gap): lld 21 never starts a segment at a gap -- `.text2` at 0xc000 or at 0x30000 shares
`.text`'s PT_LOAD, whose file bytes it pads over the gap (0x30004 of them); GNU ld 2.46 keeps one
segment over the 0x4000 gap and starts a new one past 64 KiB, its maximum page size there (see "ELF
segments are aligned to 4 KiB" above).  Besides the images' segments and file sizes, this decides
R_ARM_SBREL32's value for a symbol past such a gap: lld measures `.text2`'s from 0 (`--no-rosegment`;
0x8000 in its default layout), bnld from 0xc000 or 0x30000.  Options: (a) as lld: no new segment at a
gap (a large gap costs that many file bytes, as in lld); (b) as GNU ld: a new segment only past the
maximum page size, with the 64 KiB alignment fix; (c) keep the 4 KiB split.  Recommendation: (a),
bnld following lld, unless the file size a gap costs rules it out; (b) otherwise.

### bnld arm32: four cases where R_ARM_SBREL32's static base or an array bound differs from lld's — 🔴 NEEDS DECISION (found 2026-12-09, work-2, reviewing the SBREL32 follow-up; with the two layout entries above)

Since binate `686942349`, bnld gives an empty section of a scripted layout the static base lld
does: it models how lld forms the layout's PT_LOADs (the sections lld drops, the flags of one with
no inputs, the ELF headers' PT_LOAD first) and measures an empty section from the nearest
non-empty section in its PT_LOAD (claude-todo-done.md, "an empty section's static base in three
scripted layouts").  Four differences from lld 21 (--no-rosegment) remain, each probed 2026-12-09
or 2026-12-10:
1. With MEMORY regions lld gives the ELF headers a PT_LOAD of their own (R, at the region's
   start), apart from `.text`'s, so a symbol 0x10 into `.text` reads 0x10; bnld's first segment
   backs up over the headers (binate `912322406`), so it reads 0x1010 -- drivers/firmware-arm.bn's
   shape.
2. lld keeps an init array whose input sections are all empty as an empty output section and
   defines its bounds there; bnld's Link leaves the kind out and defines them at the ELF headers,
   as for a missing array.  Start and end agree either way; an ABS word differs.
3. lld starts a PT_LOAD at an empty section it keeps ahead of a non-empty one, where bnld's segment
   starts at the non-empty one (probed 2026-12-10: `.bss` holding empty writable inputs at 0x9004,
   `.data` at 0x9008 -- lld measures a symbol in either from 0x9004, reading 0 and 4; bnld reads
   the one in `.bss` as 0xfffffffc and the one in `.data` as 0).  With no gap they agree.
4. lld maps the ELF headers only where they fit below the first section within its page (its
   allocateHeaders: the header size at most the first address less that address rounded down to
   the maximum page size); otherwise no PT_LOAD maps them, and the first starts at the first
   section.  bnld's first segment always backs up over the headers (binate `912322406`), a page
   below a page-aligned first section ("load base too low to hold the ELF headers" where it
   cannot).  Probed 2026-12-10: with `.text` at 0x10000, lld at 64 KiB or 4 KiB pages measures a
   symbol 0x14 into it from 0x10000 (0x14), bnld from 0xf000 (0x1014); with `.text` at 0x8000,
   lld's 64 KiB pages map the headers at 0 (0x8014), its 4 KiB ones not at all (0x14), and bnld
   at 0x7000 (0x1014).  The headers' PT_LOAD being read-only, lld gives a writable first section
   one of its own (`.e0 0x7800 : { s = .; }`, then `.data` at 0x8000: a symbol at `.data`'s start
   reads 0 at 4 KiB pages), where bnld's first segment, writable, backs up over them (0x1000).
All four change images' layout: decide them with "a gap of 4 KiB between sections starts a new
ELF segment" and "segments are aligned to 4 KiB" above.

### bnld writes no PT_GNU_RELRO, and a writable segment runs on past the RELRO sections where lld ends one — 🔴 NEEDS DECISION (found 2026-12-20, work-2, TLS stage 8's review)

bnld (pkg/binate/link) writes no PT_GNU_RELRO in any image, static or dynamic, so nothing makes the
sections a loader relocates read-only afterwards: `.got`, and the `.data.rel.ro` the native backend routes
relocatable read-only data to, expecting PT_GNU_RELRO to cover it (claude-todo-done.md, "rodata_relro").
lld 21 treats the thread-local sections and `.got` as RELRO and by default (-z relro) ends a PT_LOAD where
they end, starting a new one for what follows (probed 2026-12-20, an arm32 script placing `.tdata` /
`.tbss`, then `.data` and `.bss`; with -z norelro `.bss` joins the writable PT_LOAD).  bnld's segment runs
on, there and after a `.got`.  Besides the protection, this moves R_ARM_SBREL32's static base: lld measures
one in the section after the template from the new PT_LOAD, and an empty section there has no static base,
where bnld measures from the segment it continues.  Options: (a) as lld: PT_GNU_RELRO over the RELRO
sections and a PT_LOAD ending where they end, in Link's images and in a scripted layout's derived
segments; (b) PT_GNU_RELRO in dynamic images only, static layouts' segments kept; (c) leave it.
Recommendation: (a), bnld following lld; decide it with "a gap of 4 KiB between sections starts a new ELF
segment" and the R_ARM_SBREL32 entry above.

### bnld's scripted layouts start an output section at the location counter and pad inside it; lld and GNU ld align its start — 🔴 NEEDS DECISION (found 2026-12-20, work-2, TLS stage 8's review)

The LayoutBuilder (pkg/binate/link) starts a section where the location counter stands at its first
content op and aligns each input inside it, so the padding before an input with a larger alignment is part
of the section; lld 21 and GNU ld 2.46 align an output section's start to the largest alignment of its
inputs, the padding before it.  A symbol a driver defines at a section's start (SymbolAtDot before its
first input) can therefore sit below lld's, as can the section's address.  It predates the TLS work and
applies to every section; stage 8's review met it with `.tdata` / `.tbss`.  Options: (a) as both linkers:
align a section's start to its inputs' largest alignment -- the builder learns that only as inputs are
placed, so a section's start, and the symbols defined in it, would be fixed only once its inputs are known;
(b) keep it, a driver aligning a section with SectionAlign where it matters.  Recommendation: (a), bnld
following both linkers.

### bnld: no x86-64 Mach-O link — macos-arm64 is its only Mach-O target, so x86-64's thread-local variables wait on one — 🔴 OPEN (found 2026-12-21, work-2, TLS stage 9's survey; user 2026-12-21: "arm64 now, x86-64 later (Recommended)")

bnld's Mach-O reader (pkg/binate/link, parse_macho.bn) takes an x86-64 object only when it has no
relocations ("non-arm64 Mach-O relocations not yet supported"), LinkDynMacho links arm64 alone ("dynamic
Mach-O linking supports arm64 only"), bnld's `-target` offers macos-arm64 alone, and bnc's `--linker bnld`
turns down x86-64 Darwin, so bnc's x86-64 Darwin programs link only through clang and ld64.  Needed: the
reader's X86_64_RELOC_* relocations (a numbering of their own: UNSIGNED, SIGNED and SIGNED_1 / 2 / 4,
BRANCH, GOT_LOAD, GOT, SUBTRACTOR, TLV), x86-64 stubs, and the writer's x86-64 header and load commands;
then X86_64_RELOC_TLV (`movq _x@TLVP(%rip)`, which the linkers may rewrite to a `leaq` for a descriptor
in the image) on the arm64 thread-local support (TLS series stage 9, plan-tls.md).  Check against ld64 and
ld64.lld on this host: clang -arch x86_64 builds the objects, and Rosetta runs the images.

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

### A generic interface's instance at a `len` head has all its methods resolved: what its other methods read is a false cycle — ⏸ BACK-BURNERED (again 2027-01-01, work-6: the forms below still fail on main; 279's form compiles since binate `d153066f6`, its `.xfail.all` removed in `fc3b7a8e1`, user: "Fold in now"); was ⏸ BACK-BURNERED (2026-12-08, work-1 self-drive batch: forming the instance is the cycle, see the last paragraph); was 🔴 OPEN (minor: a valid program rejected; found 2026-12-07, work-1, review of the interface-method `len` head change; pre-existing)

`const K = len(gv.M(K))`, `var gv *G[int]`, `interface G[T any] { M(x int) [3]T; N() Box[T] }`, `type Box[T any]
struct { a [K]T }` is "constant definition cycle involving `K`" (checked 2026-12-07 with a bnc built from the batch
landed at binate main `b95356b0c`).  The head needs only M's one result (spec decl.var.type-acyclic,
decl.const.acyclic).  A non-generic interface's head method is found by its declaration and its result resolved alone
(binate `b25509fe7`: ifaceHeadSource, ifaceMethodSource, check/check_len_head_iface.bn), but a generic interface's
instance has all its methods resolved when it is formed, so N's result reads Box[int], whose length reads K.  Fix:
resolve the head method's result alone for an instance too; a unit test of the form, in both declaration orders.

Back-burnered 2026-12-08 (work-1 self-drive batch): the cycle is not in the head walk but in forming `gv`'s
type.  calleeResult (check_var_head.bn) defines `gv` on demand (lookupDeclOnDemand) before ifaceHeadResult can
find M, and forming `*G[int]` builds the instance, whose population (populateInstantiatedInterface) resolves
every method's signature -- an interface's methods are part of its type -- so N's `Box[int]` reads K.  A
generic struct's instance does not (its methods' results resolve alone, instanceMethodResult), and only
abstract struct instances are postponed (check_generic_postpone.bn).  A fix resolves the head before the
variable is defined, as funcNotDefined does for a function: the variable's declared type, read syntactically
as (a pointer to) an instance of the batch's generic interface, gives the method's declaration (its own or an
ancestor's, generic parents included) and its result is resolved alone with the type parameters bound to the
written arguments -- with aliases of the instance and `.bni` variables to cover.  The code it changes
(calleeResult, ifaceHeadSource) is where several sessions' `len` head work is in flight (3419, 3482, 3491).

So, found 2026-12-16 (work-1 self-drive batch):
`interface Ifc[U any] { H(x int) [3]int; G(u [sizeof(U)]uint8) int }`, `type X struct { b [K]uint8 }`,
`const K = 16 + len(bw.H(K))` and `var bw *Ifc[X]` declared after K are "constant definition cycle involving `K`"
and "cyclic type definition involving `Ifc`", where with `var bw` declared first K is 19 (resolvingVarMethod, the
variable's type being resolved): defining `bw` on demand forms Ifc[X], whose G reads X's layout.  The same with a
generic struct (`var bw Box[X]`) is 19 in either order.

So too in a variable's `len` chain (found 2026-12-27, temp-5, review of the gate change following calls on a generic
interface's instance; on main at binate `4599d589a` and with that change alike, in every order): with `type J =
[len(V)]int8` and `var W @GI[int8]`, `var V [len(W.m())]J` is "cyclic type definition involving `GI`" or a V cycle
when GI's other method reads V (`interface GI[X any] { m() [3]X; n() [len(V)]X }`, either method first), when m's
result names a type whose length reads V (`m() [3]L` with `type L = [len(V)]int8`), and when m's parameter reads V
(`m(a *([len(V)]int8)) [3]X`, called `W.m(nil)`).  The non-generic interface's forms compile
(TestLenVarGateIfaceRecvInEveryOrder).  Reading W, the chain forms GI[int8], resolving every method's signature.
Checked 2026-12-31 (work-6) on main at binate `4653c00de`, each form in its written order and reversed: the
first paragraph's `gv.M(K)` form gives K = 3 in both (already on main at `2a5c944e6`), and the last paragraph's form
with m declared first prints 3 3 in both, since binate `d153066f6` (a variable's `len` chain read while an instance
is built); `var bw` declared after K, n declared before m (either declaration order), `m() [3]L` ("invalid recursive
type alias L" or "cyclic type definition involving `GI`") and the parameter form still fail.  Tests: conformance
spec/09-declarations-and-scope 279_len_var_generic_iface_other_method (m first; passes, its `.xfail.all` removed in
binate `fc3b7a8e1`) and 310_len_var_generic_iface_other_method_first (n first, `.xfail.all`).

### A local constant of a type being built, in a function literal in that type's own array length, is rejected as a constant cycle — ⏸ BACK-BURNERED (2026-12-15, work-3, self-drive batch 5: traced, the fix defers a headless operand's literal bodies or lets a local constant wait, see the last paragraph); was 🔴 OPEN (minor: a valid program rejected, an unlikely form; found 2026-12-11, work-6, a review of self-drive batch 3)

With `type W[T any] int8`, `type H struct { arr [2]int }` and `func h(f *func() int) H { var x H; return x
}`, `type R W[[len(h(func() int { const L R = 1; return 0 }).arr)]int8]` reports "constant definition cycle
involving `L`" (before batch 3's constant-type change, other errors).  The length
is h's result's `.arr`, by its head alone (spec decl.var.type-acyclic): it needs nothing in the literal's
body, and L is named nowhere, so L is on no cycle; `var l R` in its place compiles and runs.  Suspected
cause: the literal's body, part of a `len` operand checked in full later (lenChecksQueue), is checked while
R is still being built, and a constant of type R needs R's underlying type -- constTypeBeingBuilt takes
that for the cycle of a constant R's definition reads.  Fix: check such an operand once the type it is
written in is built, or let a constant no definition reads wait for its type.  Test: none yet; a unit test
with the program above, expecting no error, with the fix.

Notes (2026-12-15, work-3, self-drive batch 5, no code written; still so on main at binate `68e00e8be`).  The
length is not "by its head alone": `h(...).arr` is no head form (§9.2 decl.var.type-acyclic: "`len(h(func() int {
return len(v) }).arr)` v's"), so it needs, throughout the operand, the constants it names and the array lengths
written in the types it writes.  L is named nowhere, and `R` written as a name holds no length, so the length needs
neither -- no cycle, as the entry says; main agrees on the neighbours: it accepts `var l R` in L's place and `type T
[len(h(func() int { var a T; _ = a; return 0 }).arr)]int8`, and rejects the spec's `const K = len(h(func() int { var
a [K]int; _ = a; return 0 }).arr)`.  Cause: the operand has no head (initHeadType gives none to a selector), so
lenOperandType checks it in full at once (lenQueuedHead nil -> checkDimOperand) while R is collected; the literal's
body checks `const L R = 1` (checkConstDecl -> defineCheckedConst -> constTypeBeingBuilt), and a constant whose
declared type is being built is taken for one the type's definition reads.  Not a narrow fix: (a) check a headless
operand's function-literal bodies with the batch's checks, typing the operand without them and finding what its
length needs with the by-name read walk, so `[K]int` in such a body stays K's cycle; or (b) let a local constant
whose type is being built wait for it inside a body being checked -- no such wait exists.  Probes: the session
scratch's a5/e3582 (not durable).

### A generic type's field length read through generic functions' or methods' results that each read two of the next takes time exponential in the chain in a `.bni` — 🔴 OPEN (minor: compile time on a deep program; the `.bn` forms fixed by binate `3071cfadf`, 2026-12-18; found 2026-12-11 by a review of work-6's self-drive batch 3; pre-existing: the same with a bnc built from main before it)

The `.bn` forms are fixed (binate `3071cfadf`; claude-todo-done.md): 0.03 s at 30 links.  In a `.bni` the chain is
as slow as they were: a `.bni` generic's result type is not kept even outside a build (bniInstanceResult), so each
read resolves the rest of the chain again (from 3071cfadf's message; not traced further).  Fix: keep a `.bni`
generic's result type as a `.bn`'s is kept (keepInstanceChain, under resultKeepable's conditions); test: the chain
at 30 links in a `.bni`, of functions and of methods.

Keeping alone does not fix it (2026-12-18, work-1, merging the `.bni` generic-chains fix -- the entry "A `.bni`
constant read through the `.bni`'s generic functions' results" -- onto 3071cfadf).  That fix keeps a `.bni`
generic's result type outside a build (BniBuild.GenericChains, genericChains).  Keeping it while an instance is
built too, in the scope of the `.bni` build's buildChains a head read opens (keptInstanceChain reading and
keepInstanceChain keeping through headChains, as the batch's BuildChains), left the test this entry asks for --
genericChainTwoSrc(30, methods) with its package changed to `pkg/q`, loaded by loadChainBni, both forms -- running
past 60 s, so that part was not landed.  Something else re-resolves the chain while the instance is built (not
traced): look at whether a `.bni` head read opens a scope at all there (openHeadScope from initHeadType), and at
bniInstanceResult's skipDemand and bniBoundCallResult, which keeps nothing.

### A concrete instance of a chain of generic structs, each holding a pointer to the next, is rejected as "generic instantiation nested too deeply" at 200 links — ⏸ BACK-BURNERED (2026-12-18, temp-5, self-drive batch 3: the spec allows the bound as written; lifting it is a language decision, see the last paragraph); was 🟡 IN PROGRESS (claimed 2026-12-18, temp-5); was 🔴 OPEN (minor: a false rejection of a deep program; found 2026-12-17, temp-5, self-drive batch 2, probing the expansion graph's crash above; pre-existing on main)

`var V S0[int8]` with `type S<i>[T any] struct { x T; p *S<i+1>[T] }` for each i, the last `struct { x T }`,
compiles and runs at 100 links and is rejected at 200 (and 4,000) with one "generic instantiation nested too deeply
(cyclic or unbounded type argument?)", at S128's declaration, in either declaration order of the types.
gen.mono.nesting does not count "an instantiation of a generic type other than an interface as the element type of a
raw or managed pointer", so S1[int8], behind S0[int8]'s pointer, is not worked out inside S0[int8]'s, and V's type
needs a chain of one.  With no instance named (TestPostponedChainsAccepted), 300 links are accepted: the abstract
instances a generic's own declaration names behind a pointer are postponed (postponeInstance,
check_generic_postpone.bn); a concrete instance's are likely built in place, one inside another (not traced).  Fix:
do not count a pointer's element instance toward the depth bound, or postpone concrete instances behind a pointer as
abstract ones are (the entry "A pointer to an alias of a generic type's instance is a false cycle" names extending
postponement to concrete instances as its fix too); test: conformance 1808_generic_pointer_chain_instance (expected
to fail in every mode, `.xfail.all`).

Looked at 2026-12-18 (temp-5, self-drive batch 3): the paragraph above misreads the rule.  gen.mono.nesting leaves a
pointer's element type out only among the instantiations whose type arguments contain type parameters ("It counts an
instantiation whose type arguments contain type parameters, as a generic declaration's own fields and signatures name
it ..., except an instantiation of a generic type other than an interface as the element type of a raw or managed
pointer"; docs `794b6b0`, "gen.mono.nesting counts what the implementation nests").  S1[int8], named in S0[int8]'s
fields, counts, so rejecting the 200-link chain conforms -- and conformance 1808's comment says otherwise, its
`.xfail.all` marking as a failure what the spec allows.  Tried: postponing a concrete instance named behind a pointer
while another instance is built, as abstract ones are, and building the ones a build postponed one after another
once the outermost build ends (counted against its build budget, before its layout waits and deferred checks are
flushed).  The builds are then no longer nested, but the chain of instance checks is bounded as well
(MAX_INSTANCE_DEPTH, check_instance_drain.bn): 1,000 links are rejected with "generic instantiation nested too deeply
(polymorphic recursion?): S1[int8] names S2[int8], and so on through 128 levels"; and TestUnnamedBuildKeepsLimits
reaches the nesting limit through such a chain (C[[100]uint8] naming C[[99]uint8] behind a pointer), which no longer
reached it.  Decision needed: (a) keep the bound as the spec words it -- make 1808 a test of the rejection
(`.error`, its comment corrected) and close this; or (b) leave a pointer's element type out of the chain for every
instantiation (a spec change), then postpone concrete instances behind a pointer as tried, leave those names out of
the instance-check chain too, and move TestUnnamedBuildKeepsLimits to a chain held by value.

### Past a stop the by-name walk does not model, a `.bni` variable's length reads ahead the constants and variables it names, where a `.bn` evaluates them in place: errors come in another order, and the `.bn`'s chains past a stop overflow the stack — ⏸ BACK-BURNERED, NEEDS DECISION (2026-12-17, temp-5, self-drive batch 2: see the last paragraph; the part of "In a `.bni` variable, an instance's own errors come after what is read ahead after it" its fix left; pre-existing in other forms)

A `.bni` variable's walk and its `len` chain's (stepBniVar, and stepHeadVar in a `.bni` build) read in place what
its length reads, in order, up to a form the read scans do not model (a stop: a package-qualified name, an instance
whose generic reads more than its type parameters, a struct literal with keys, a method call they cannot follow);
past one they still read ahead the constants and variables the length names, a `len` operand's variable along its
chain alone (readSkippedPastStop, check/bni_by_name_func.bn).  A `.bn`'s walks (stepReadsAhead) make every read past
a stop in its place.  The `.bni` reads ahead past a stop because, read in place, a chain of variables each reading
the next past one nests a level for each: `var A<i> [len(GC[int8]{}) - 2 + len(A<i+1>)]int8`, with `const Z = 1` and
`type GC[E any] [Z + sizeof(E)]uint8`, and its forms through the next one's element (`len(A<i+1>[0])`) and through a
constant reading its length, crashed at 3,000 links, where the `.bni`'s old order (every name its lengths read
defined first) kept them flat.

So, first, the errors past a stop come in another order: in TestInstanceNamingPackageTypeKeepsStop (`type GK[E any]
struct { a T0; e E }`, `var A [sizeof(GK[int8]) + len(W)]int8`, `var W [2 / 0]int8`, `type T0 struct { a [1 / 0]int8
}`) a `.bn` reports T0's error first and a `.bni` W's; and where the stop's evaluation stops at an error, the `.bni`
reports what it read past it besides (as in "The by-name walk resolves ahead what an array length reads past where
its evaluation stops").  Second, a `.bn`'s chains past a stop overflow the stack where no `.bni` declares the
variables (a main package's): the GC chain above at 3,000 links, as on main, and the package-qualified one (the
entry above); with a `.bni` declaring them, the `.bn` of the GC chain compiled at 3,000.

Options: (a) close the stops one form at a time, each a fix of its own -- the package-qualified name (the entry
above), an instance whose generic reads more than its type parameters (the last paragraph of "What a constant's
declared type's array lengths read is not resolved ahead") -- until the scans model every form a chain can go
through, when the two walks agree and neither nests; (b) read ahead past a stop in a `.bn` too, as the `.bni` does,
making the two agree now (with the `.bni`'s order and its extra reports past an erroring stop in both); (c) both,
(b) now and (a) as it comes.

Another stop form (found 2026-12-23, on main too): an index of a call's result -- `len(G1()[0])` with `var G1 F1`,
`type F1 *func() [1][len(G2()[0])]int8`, or `len(G1.f()[0])` through a field -- is no form collectExprReads
models (an index whose base is a call), so a chain of them overflows the stack: in a `.bn` at 1,000 links with a
bnc built from main and with the method-selection change, in a `.bni` at 6,000 with that change (main not
tried); the same chain through a field's element (`len(G1.a[0])`) compiles at 6,000.

Three more forms whose deep `.bn` chains nest (found 2026-12-23, review of the method-selection change; on main
too), each overflowing at 750 links in declaration order (500 compile, as does the reversed order): a field called
through a field (`len(G1.s.f())` with `var G1 S1`, `type S1 struct { s R1 }`, `type R1 struct { f F1 }`), a
dereference of a call's result (`len(*G1())`: the pointee type is not read ahead), and a call through a
dereference (`len((*G1)())`).

A field of a call's result is one too (found 2026-12-25, work-6, revert checks of the change taking a `len`
operand's calls' results alone; on main too): with `func f<i>() S<i>` and `type S<i> struct { arr
[len(f<i+1>().arr)]int8 }`, `const Z = len(f0().arr)` crashes bnc (SIGSEGV, a stack overflow) at 800 links (400
compile) with a bnc built from main at a005e5606, and with one built from main at 07745455c plus that change:
selecting `arr` collects S<i+1> on demand (readyMemberBase, collectTypeOnDemand), whose field's length checks the
next selection, one inside another.

An index of a call's result is one too (found 2026-12-27, work-6, a review of the change taking a `len` operand's
calls' results alone): with `func f<i>() [2][len(f<i+1>()[0])]int8`, `var V = f0()[0]` and `type T [len(V)]int8`, or
the same through methods (`func (s S<i>) M() [2][len(S<i+1>{}.M()[0])]int8`, `var V = S0{}.M()[0]`), a bnc built from
main at binate 049107a83 compiles 130 links and crashes (SIGSEGV, a stack overflow) at 1,000, the result types worked
out one inside another.  With that change each result is resolved alone, one inside another up to MAX_RESULT_NESTING,
and the chain is rejected from 129 links ("result type of f128 nests too deeply"), as spec decl.order.nesting allows
(a bound of at least 128; user, 2026-12-27: "Accept, record it (Recommended)").  Walking such a chain link by link,
as head forms (`len(f<i+1>())`, accepted at 3,000 links) are, would accept it.

### Is an opaque type's layout available to a `.bni` generic instantiated in its own package's `.bn`? `var W [len(G[Box]{})]int8` in the `.bn`, with `type Box` and `type G[E any] [sizeof(E)]uint8` in the `.bni`, is rejected — 🔴 NEEDS DECISION (found 2026-12-17, temp-5, a review of self-drive batch 2; pre-existing: main the same)

With `type Box` (an opaque export) and `type G[E any] [sizeof(E)]uint8` in pkg/ql8.bni, and Box defined in full in
ql8.bn, ql8.bn's `var W [len(G[Box]{})]int8` is "cannot take sizeof/alignof of an opaque type (its layout is not
available here) (in G[Box], instantiated at ql8.bn:8:13)", at the `.bni`'s `sizeof(E)`; a generic alias behaves the
same.  Spec type.opaque.by-value: a type is opaque where its layout is not available, "an opaque export seen from
outside its package's `.bn` (from another package, or through the package's own `.bni`)".  The instance is formed in
the `.bn`, where Box's layout is known, and its body is the `.bni`'s declaration; the text does not settle which
governs.  Options: (a) an instance's body is checked where it is instantiated, so Box's layout is available in its
own package's `.bn` -- accept, and say so in the spec; (b) a `.bni` generic's body is read through the `.bni`, where
Box is opaque -- keep rejecting, and say so in the spec.

### A constant's walk resolves its `len` operands' heads and the names it reads before its other reads, so a type's or an instance's error comes after theirs — ⏸ BACK-BURNERED (2026-12-17, temp-5, self-drive batch 2: the fix restructures both constants' walks, see the last paragraph) (minor: diagnostic order; found 2026-12-17, temp-5, self-drive batch 2, fixing the entry before this one, of which it was a part; pre-existing)

With `type GB[E any] [1 / (sizeof(E) - 1)]uint8` and `type W [2 / 0]int8`, `const K = cast(int, sizeof(GB[int8])) +
len(W{})` reports W's error before GB[int8]'s, in a `.bn` and a `.bni`, where a variable's length of the same form
reports GB[int8]'s first.  A `.bn` constant's walk (stepConstByName, check/check_by_name_const.bn) resolves its
`len` operands' heads first (stepConstHeads: W's), then the constants it names (its deps), then its other reads,
where it leaves an instance to the evaluation (pushInstanceRead skips a constant's call: a group member's type
argument may use `iota`, which the walk does not bind); a `.bni` constant's (stepBniConst) resolves the constants
and variables it names, then the types it names (tdeps, hdeps), and reads no instance ahead.  So by the same order
(not run), with `const J = 2 / 0` and `type T [2 / 0]int8`, `const K = cast(int, sizeof(T)) + J` reports J's error
before T's.

Fix: one list of reads in evaluation order for both walks (collectExprReads with heads), the constants and variables
among them, keeping what the deps loop decides besides order -- a method head's arguments as dependencies only when
it has no head (constMethodHead), an `iota` a generic's result length reads (groupIota) -- and making an instance in
the constant's own file (enterConstFileScope: the walk's reads run in the scope of whichever declaration read the
constant) and, for a group's member, at its `iota` (enterIotaSpec).  Reading instances ahead in a `.bn` constant's
other reads alone, so made (tried while fixing the entry before this one), leaves these forms unchanged: the heads
and the names still come first.  Tests: the constant forms of TestInstanceErrorBeforeLaterReads
(check_by_name_instance_order_test.bn) -- W read as a `len` head and by `sizeof`, a `len` head of GB[int8] and of a
generic function's instance, and a const group member whose instance's type argument uses `iota` -- in a `.bn` and a
`.bni`.

### A chain of constants each laying out a type through a generic's instance that holds it by value overflows the stack: `const K<i> = 1 + sizeof(GX[T<i>])`, `type T<i> struct { a [K<i+1>]int8 }` — ⏸ BACK-BURNERED (2026-12-16, temp-5, self-drive batch of 12: larger than a batch item, findings below); was 🔴 OPEN (minor: a crash on a deep program; found 2026-12-11, temp-5, the second review of the self-drive batch's bound `len` follow; pre-existing)

With `type GX[E any] struct { a E }`, `const K<i> = 1 + sizeof(GX[T<i>])` and `type T<i> struct { a [K<i+1>]int8 }`
for each i, ending in `const K<n> = 1`, crashes bnc (SIGSEGV, a stack overflow) on main at 700 links in a `.bn` (400
compile) and 1,000 in a `.bni` (700 compile).  The same chain read through a bound `len` head, `const K<i> = 1 +
len(GC[GX[T<i>]]{})` with `type GC[F any] [sizeof(F)]uint8`, is rejected on main past about 128 links (60 compile)
with a false "generic instantiation nested too deeply" (main resolves the instance in full, a build per link), and so
it is with the self-drive batch, whose follow of the instance in its build's place counts toward the same bound.  The
by-name walks read ahead the layouts of the types a `sizeof` operand or a bound type argument holds by value
(addValueNames; collectTypeExprNames and headLayoutNames in a `.bni`), but stop at an instance -- an instance may hold
its type argument behind a pointer (`type GP[E any] struct { p *E }`), so reading that argument's layout ahead could
make a false cycle -- and the layout is then readied where it is read, a level of recursion per link: readyBoundTypes,
or the instance's build, collects T<i> on demand, whose length evaluates K<i+1>.

The same false error, on main and with the batch, ends chains whose first link's instance is built where the batch
reaches a declaration naming it in turn -- `type H<i> = GC[T<i>]` with `len(H<i>{})`, `type N<i> GC[T<i>]` with
`len(N<i>{})`, `func Id<i>() GC[T<i>]` with `len(Id<i>())` -- past about 128 links (100 compile), in a `.bn` and a
`.bni`: the build collects T0 on demand, nothing is read ahead inside a build (headChainsKept), and each later link
nests a level inside it (main builds the link's instance; the batch follows it in the build's place).  Reading ahead,
on the walk of the declaration that names the instance, the layouts its build takes -- through the instance, the type
arguments its length takes the layout of -- would resolve these flat too.

Fix: read ahead through an instance the type arguments its generic holds by value, decided from the declarations
(typeHoldsParam, which today stops at an instance, extended through generics declared with instances, with a guard for
generics holding each other), in both walks; deep unit tests of `sizeof(GX[T<i>])` and `len(GC[GX[T<i>]]{})` chains in
a `.bn` and a `.bni`, and a test that `GP[T]` (a pointer) reads nothing ahead.  The same extension would let a length
take a layout through an instance: `type GV[E any, T any] GA[E, GX[T]]` with `type GA[E any, F any] [sizeof(F)]E`
makes `const K = 16 + len(GV[[K]uint8, int16]{})` a false constant cycle (K is 24), on main too, and so does `type
GA2[E any, F any] [sizeof(GX[F])]E`.

Back-burnered 2026-12-16 (temp-5, self-drive batch of 12; claimed, sized, not started).  The fix is larger than a
batch item: typeHoldsParam (check_len_syntax.bn) is syntactic, and "a generic holds its type parameter j by value"
through instances needs an analysis of its own over the generics' declarations, read once each on a walk with a
dependency graph as genericLenParams is (walkedLenParams, lenParamsDepend: a chain of generics declared through each
other's instances must not recurse) and guarded against generics holding each other; then the checker threaded into
typeHoldsParam's 9 callers, lenTakesLayoutOf's, addValueNames' 6 and addArgValueNames, and the `.bni` walk's
collectTypeExprNames (7 callers) and headLayoutNames; and the third paragraph's instances built in a declaration's
turn are another path again (nothing is read ahead inside a build).  The `len` head no-array fix's alias layout read
(pushAliasLayoutFrom, not landed yet) reads an alias's layout through the type it is bound to, resolved; an instance
has no such resolved type before its build, which is why this needs the declarations' analysis.

Also (found 2026-12-16, temp-5, a review of the self-drive batch of 12; main overflows the same way): a chain whose
links read past such an instance, `var V<i> [sizeof(GS[S]) * 0 + 1 + len(V<i+1>)]int8` with `type GS[E any] struct {
e E }` and `type S struct { x int8 }`, overflows the stack at 6,000 links.  The instance's own layout takes S's, so
it is a stop (collectInstanceLayoutReads: an argument the declared type holds by value may hold no type of the
package), and each later link nests a level.  The fix above, reading S's layout ahead through the instance where its
layout is taken, would read it flat; a chain through `sizeof(GB[S])` with `type GB[E any] [sizeof(E)]uint8`, whose
length takes S's layout, already compiles that way.

### MAX_BUILD_NESTING does not keep the checker off the end of the stack at -O0: 84 nested builds of a constant chain overflow it — 🔴 OPEN (minor: a crash on a deep program, in a debug bnc or a unit-test binary; found 2026-12-11, temp-5, testing the self-drive batch's nesting bound for `len` heads' follows; pre-existing)

MAX_BUILD_NESTING (128, check_generic_build.bn) stops nested instance builds "well below the native stack budget".  A
chain whose levels each run through a constant's check and a type's collection -- `type GC[F any] [sizeof(F)]uint8`,
then for each i `type H<i> = GC[T<i>]`, `const C<i> = 1 + len(H<i>{})` and `type T<i> struct { a [C<i+1>]int8 }`: the
alias resolved in turn builds GC[T0], whose build collects T0, whose length checks C1, whose head builds GC[T1] inside
it, and so on -- takes about 56 frames and 100 KB of stack per level in check's unit-test binary (-O0), which
overflows its 8 MB at 84 nested builds, before the bound; the -O2 bnc reports the bound at 128.  Checked 2026-12-11
with check's test binary built from main's checker and a test checking that chain at 2,000 links.  The self-drive
batch's follows of `len` heads' instances count toward the same bound and overflow the same way (at 122 nested follows
of `func Id<i>() GC[T<i>]` chains), so no unit test can check the bound on such chains; a debug bnc (build-bnc.sh
--debug) crashes on them too, and a bnc built by a native backend was not checked.

Fix (a choice): a bound that holds at -O0 -- a lower count (64 levels take about 6 MB there), a count weighted by what
a level costs, or a check of the stack's own depth beside the count -- with a unit test of such a chain past the
bound.

### Compiling an instance over a DAG-shaped unnamed type takes time exponential in its depth: `var v W[*A0]` with `type A<i> = struct { a *A<i+1>; b *A<i+1> }` — 🟡 IN PROGRESS (claimed 2026-12-28, work-1; user: "yes"); was 🔴 OPEN (minor: compile time on a deep shared type; found 2026-12-21, a review of work-1's self-drive batch 29; pre-existing, bnc-0.0.17 alike)

With `type W[T any] int8`, a chain of aliases of structs, each with two fields pointing to the next level and the
last `struct { a W[[2]int8]; b int }`, and `var v W[*A0]`, a build takes user time doubling per level: 0.61 s at 16
levels, 2.12 s at 18, 8.93 s at 20 and 36.6 s at 22 (a bnc built from binate main `a005e5606`; bnc-0.0.17 9.10 s at
20).  The checker's part landed (binate `8d29d0d31`, done log); what is left is IR-gen's.

Traced (2026-12-28, work-1): (1) naming an instance maps its type arguments to IR-gen's types with the alias memo off
(irAliasFromChecker keeps a mapping only when not NamingInstances, and irStructFromChecker builds a fresh `__anon_`
struct per path while naming), and iriface.CanonicalIfaceType and completeIfaceAliasStubsIn rewrite the result as a
tree, so each takes every path in turn; (2) irutil.MangleTypeArg spells an anonymous struct argument out field by
field, so the name itself is 2^n long -- 322 bytes at 4 levels, 19,474 at 10 and 311,314 at 14 for `var q *U =
h[S](p)`, S an alias of a struct over such a chain -- and at 16 levels ld fails its `name.size() <= maxLength`
assertion.  (2) landed (binate `ef9ca19ce`, back-references; done log): names are now linear, 168 bytes at 10 levels
and 280 at 18, but the time is still (1)'s, which `Pair[P(k-1), P(k-1)]` chains and chains of interface instances hit
too (a `Pair` chain 2.15 s at 18 levels as a review measured, an interface chain 1.65 s at 16): (1) wants a memo per
naming.  Test: a conformance test compiling and running an instance over a DAG-shaped type around 30 levels deep, on
every backend.

### A type past the depth limit is reported at each layout read of it, and again where a later package reads the layout of a type an earlier package formed and reported — 🟡 IN PROGRESS (claimed 2027-01-01, work-1; user: "Next commit (Recommended)", after the formed-type depth change lands) (minor: duplicate reports; the per-read reports are on main)

readyLayout (check_layout_prepare.bn) reports a type a layout read finds past the limit at every read, whether or
not a report of the same type stands: on main, a program whose E and Y each read `sizeof(G)`, G nesting past the
limit by value, reports G twice (TestDeepLayoutReadAfterReadInsideWalk's program, lines 4 and 6).  With the
formed-type depth change, a type reported where an earlier package forms it (pkg l1's `var X [2]B0`, B0 nesting
1024 levels by value) is reported again where a later package reads its layout (`type T [sizeof([2]l1.B0)]int`);
the other order is reported once, as the formed measure consults the marks (depthCovered).  Found by the formed
change's third review (probe p9).

Fix: readyLayout skips the report when a report of t itself stands (`depthMarked(c, t)`), not when only the types
t nests through are reported (depthCovered): TestDeepLayoutReadOfPreparedType pins that Z's read of Y is reported
after X's read reported T0, which Y holds.  TestDeepLayoutReadAfterReadInsideWalk then sees only line 4's report,
so it needs another way to see that Y's read walks G again (a read made inside another walk keeps no height).
Tried and taken out of the formed change: the skip with depthCovered failed both tests; with depthMarked, the
second.  Test: a two-package test (lib's .bn forms `[2]B0`, q reads `sizeof([2]lib.B0)`) expecting one report.

Decided (2027-01-02, after the dedupe's review; user: "Per package (Recommended)"): a depth report counts only in
the check of the package that made it.  The review found that the marks (depthMarked, depthCovered) count every
standing report since DedupFrom, which only the REPL's entry points move, so a report made in one package stands for
the same type in every package checked after it, importer or not -- so for formed types since binate `ef52e03eb`:
with liba's `var X [1]lib2.T0` (1025 levels) checked first, libb's `var Y [1]lib2.T0` gets no error of its own (libb
imports lib2, not liba).  bnc fails on liba's error, but the REPL's mid-session import, which fails a package by the
errors its own check adds (mid_session_import.bn), loads libb; and a failed REPL entry's report covers the next
import's types too.  The dedupe as first written extended this to layout reads, the one place that still reported
libb.  So a mark keeps the package its report was made in and stands only while that package is checked; the
two-package test expects a report in each package, and the second report this entry's first paragraph describes is
correct, not a duplicate.

### TestDeepLayoutReadAfterReadInsideWalk no longer makes a layout read inside another read's walk, the case its doc describes — 🔴 OPEN (minor: a test of a path it no longer reaches; found 2027-01-01, work-1, reworking the test for the layout-read dedupe; pre-existing since binate `b6ad6b5b3`)

The test's doc says E's read of G is made while X's read walks D, which reaches E through its field `s @[]E`, and
finds D as no height, so G is left unprepared and a later read walks it again.  Since binate `b6ad6b5b3` a layout
read stops at a slice, and a read reaching a declaration another read is walking is a layout cycle, reported (inside
an instance build, it waits): the program makes no read inside another walk.  Without D's slice field it reports the
same errors (a bnc at binate `ef52e03eb`: D at line 2, G at lines 4 and 6, C77), and preparing a walk that met
another read's declaration with its incomplete height (finishBatchFrame: `b.TypesPrepared.Put(f.d, h)` in place of
`noteIncompleteWalk`) fails neither main's version of the test nor the one reworked for the dedupe (Y reads H, which
holds G).  So the test checks only that a read through a prepared declaration finds its height, as
TestDeepLayoutReadOfPreparedType does.  Not run yet: whether any test in the package fails with that revert.

Fix: give the test a program that makes a read inside another read's walk -- inside an instance build that waits
(waitForLayoutHere), the one place it is not a cycle -- and check that the declaration its walk met is walked again
by a later read; or, if another test covers that branch (its full-suite revert run says), drop this one.

### A chain of a generic type's methods whose result lengths each call the next through a variable crashes the checker (stack overflow) — ⏸ BACK-BURNERED (2026-12-17, work-3, self-drive batch 7: a second attempt moves cycles' reports and drops one, see the last two paragraphs); was 🔴 OPEN (minor: a crash on a deep program; found 2026-12-08, work-6, a review of batch 2's `.bni` instance-method head change; pre-existing, bnc-0.0.17 alike)

In one `.bn`, `type Box[X any] struct { x X }`, `func (b Box[X]) M0() [len(RV.M1())]uint8`, ..., `func (b Box[X])
M999() [3]uint8`, `var RV Box[int]` and `const K = 16 + len(RV.M0())` crash bnc with SIGSEGV (bnc-0.0.17 too); 500
links compile.  Each method's collection (batchMethodOnDemand, defineBatchMethod, collectGenericMethodDecl) resolves
its result, whose length's call defines the next method on demand: one level of recursion per link.  The `.bni`
twin (the same declarations in a `.bni`) compiles 1,000 links and crashes at 1,500, in the copy of the instance's
methods (copyMethodOnDemand from each copied signature).  Fix: walk the chain by name, as a `.bni` function chain is
(bniChainResult resolves what a chain reads ahead, with no recursion).  Test: a generated chain of 2,000 links of
each form, as the other chain entries' tests.

Split (2026-12-16, work-3): this entry is the `.bn` form; the `.bni` form, a different path (the copy of the
instance's methods at the end of the `.bni`'s build), is its own entry, next.

Attempt (2026-12-16, work-3; binate branch `archive/20261216-generic-method-chain-walk`, not landed): the by-name
walk reads a generic type's method's signature ahead (startBatchMethod no longer skips a generic receiver -- a binder
cannot shadow a package name: with a `type X`, `Box[X]` is a specific instantiation, rejected), methodReadRecv takes an
instance of the batch's generic and pushMethodReadFrom finds the method through it (batchGenericOf), and a `len`
head's generic method (methodHeadDecl's (true, nil)) is defined ahead too.  The chain then compiles at 4,000 links
(0.3 s at 2,000, K = 19), but (1) defining a head's method ahead reads its whole signature, so a constant's head
(`const K = 16 + len(bx.M())`, `M() [3]T2`, `type T2 = [K]uint8`) is a false "invalid recursive type alias"
(TestLenChainHeadFormsReadConst): define ahead only from a generic method's own definition, where the operand is
checked in full and the method defined on demand anyway; and (2) the mutual cycle `A() [len(B.C())]X` / `C()
[len(B.A())]X` is reported at A, where today and in the non-generic twin it is at C (TestMethodCopyDemandDuringCopy's
`back`): C, defined from the walk, checks `B.A()` through the instance's copies, not inside A's check.  Fix (2) --
e.g. leave where it is read a method whose signature calls one being defined -- before landing.

Second attempt (2026-12-17, work-3, self-drive batch 7; binate branch `archive/20261217-generic-method-chain-walk`, not
landed): a head's generic method is defined ahead only from a generic method's own definition, and a method whose
signature calls one being defined is left where it is read (callsMethodDefining) -- the first attempt's two failures
fixed, the chain compiling at 4,000 links, and the program of "A generic method whose result's length selects another
method of a package variable's instance is undefined" compiling.  Its review (2026-12-17) found: (1) cycles still met
from the other end, so reported at another declaration than today and the non-generic twin -- a three-method cycle
(`D` for `C`, all 120 orders), a cycle through a function, a variable, an alias or a constant (`F` for `G1`;
`constant definition cycle involving K` for `result type cycle involving A` in 60 of 120 orders) -- and one report lost
(two cycles, one reported); about 30 of 570 random cyclic programs change their reports.  callsMethodDefining sees only
a direct call of a method being defined, where the read-ahead meets a cycle whenever the callee reaches a declaration
being defined by any path.  (2) The MAJOR entry "A generic type's array length reading an alias ... IR-gen panics" in
more declaration orders.  (3) Forms it does not reach: a chain read by a declaration placed before it (a variable, a
function, an alias, a field, a generic function) is "generic instantiation nested too deeply" at 200 links, a generic
struct's field still crashes at 2,000, and receivers other than a variable (`Box[int]{}.M()`, `RA[0].M()`,
`SV.b.M()`, `(*PV).M()`, `(&RV).M()`) crash at 2,000.  A fix must keep the order a cycle is met in: define ahead only a
method whose signature's reads reach nothing being defined, by any path, or keep the recursion's order with no
recursion.

### A `.bni` constant's generic method chain whose last link cycles back into it still nests a level a link — ⏸ BACK-BURNERED (2026-12-20, work-3, self-drive batch 9: two nested paths, see the last paragraph); was 🟡 IN PROGRESS (claimed 2026-12-20, work-3, self-drive batch 9; user: "do both, as a batch"); was 🔴 OPEN (minor: a crash on a deep program; found 2026-12-17 by a review of work-3's self-drive batch 7; pre-existing; the two-instance and build forms DONE, binate `a588991e9`, 2026-12-19)

binate `d4ceec8d7` resolves a `.bni` constant's `len` head on a chain of a generic type's methods (`func (b Box[X]) Mi()
[len(RV.Mi+1())]uint8`, `var RV Box[int]`) last first, with no recursion, and binate `a588991e9` follows the chain on
every instance its receivers hold, and keeps its results while an instance is built.  A chain whose last link cycles
back into it (3,000 links, the last calling M1500) crashed bnc (exit 139) before both: the walk stops at the cycle, so
the acyclic part is resolved nested, a level a link.  Receivers other than a variable are in the entry "A chain of a
generic type's methods whose result lengths each call the next through a variable crashes the checker".  Fix: on a
cycle, resolve ahead the part of the chain below it.  Probe: the review's rv/p/cycend (work-3's scratchpad).

Back-burnered (2026-12-20, work-3, self-drive batch 9): two paths nest, not one.  (1) The constant's head, the walk
(check_entry_result_order.bn).  A prototype, kept on the local branch archive/20261220-bni-entry-walk-meets-cycles, lets
the walk go on past a cycle: from the first, the methods on its work list are marked resolving
(genericState.EntryResults) with their instances named (pushInstanceNaming), as in the nested resolutions; a method
whose chain closes a cycle, or reads one that did, is resolved once its callees are; and its result, the error type, is
handed to the resolution that reads it (an error is not kept: TestBniResultChainCycleReportedAtEachRead).  On seven
short forms -- the cycle closing midway, at the entry, at a self-call, over two instances, with another chain read
before it, after it, or from a link above it -- its output is main's, byte for byte.  It must still stop where a callee
follows the read that closes the cycle: bnc prints errors in report order, and the nested resolution reports the cycle
before that callee's errors (an element type's error is reported along the chain, deepest first).  (2) Even so, every
deep form still crashes, in the copies at the `.bni` build's end: copyBniInstanceMethods copies an instance's methods
called first (copyCalledFirst, check_copy_order.bn), which on a cycle copies its entry alone, and each copy's full
signature resolution copies the next method on demand (copyMethodOnDemand), a level a link; a method being copied is
read through copyingMethodEntry and instanceEntryResult, whose walk does not run inside a copy (Speculative).  Fix: the
copy order meeting a cycle as the nested copies do (the methods on its list marked being copied), and result walks that
run inside a copy, together with the prototype; the prototype alone fixes no crash.  Probes: work-3's scratchpad
b9/mkcyc.py (`mkcyc.py <lin|two|root|self|late|early|both> <n> <dir>`).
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

Rechecked (2026-12-16, work-3, a bnc built from main at binate `e168ff39f` with work-3's batch 6): no crash now.
The forward chain (`func Gi[T any]() [len(Gi+1[int8]())]T { var r [len(Gi+1[int8]())]T; return r }`) is rejected at
250, 1,000 and 2,000 links with "generic instantiation nested too deeply (polymorphic recursion?): G1[T] names G2[T],
and so on through 128 levels", where the same chain declared last to first compiles at 1,000 (0.16 s).  gen.mono.nesting
lets an implementation bound such a chain, so whether the two orders must agree was left to the entry "A `.bni`'s chain
of generic functions' results through plain functions never reaches the nesting bound", decided 2026-12-23
(claude-todo-done.md): (c), they may differ.

### A result type cycle through a chain of generic types' methods takes time growing as about n^5 to report — 🔴 OPEN (minor: compile time on a deep invalid program; found 2026-12-14, work-3, self-drive batch 5, probing the change "check: a chain cut at the nesting bound reports the cut alone"; pre-existing: a bnc built from main before it the same)

`type Bi[T any] struct { x int }` and `func (b Bi[T]) M() [len(Bi+1[T]{}.M())]int8 { var r [len(Bi+1[T]{}.M())]int8;
return r }` for each i, the last reading `len(B0[int8]{}.M())` (or `len(B0[T]{}.M())`), read by `const K =
len(B0[int8]{}.M())`, take 0.10 s of user time at 16 links, 0.51 s at 24, 1.9 s at 32, 13.8 s at 48 and 53 s at 64 (a
bnc built from main 1e4cd938f with batch 5, since landed); 130 links ran past five minutes, before batch 5 and with
it.  The same chain ending in a constant (`[3]int8`) takes 0.10 s at 16, flat.  Each closing form is reported
"undefined: M" at the last link, not as a result type cycle: work-6's claimed entry on a method whose result type's
length calls it through a receiver other than a package variable, which names this composite literal's method form.
A profile at 48 links: the time is in copying each instance's generic method on demand (findMethod ->
copyMethodOnDemand -> copyLaterMethod -> copyGenericMethod -> resolveFuncDeclType), whose result's `len` calls the
next instance's method, copied the same way, and about a tenth in rebuilding the instantiation cache's index
(syncedCacheIndex).  Not traced: likely a copy whose result fails is not kept, so each link's copy walks the rest of
the chain again.  Fix: likely with work-6's change (such a call typed by its callee's result alone while that result
is being defined) -- time the chain after it; test: the 64-link chain in a unit test, reported once, quickly.

Timed again (2026-12-28, work-6) with a bnc built from main a0ea32b78's tree, which types such a call by its
callee's result alone, the chain closing with `len(B0[T]{}.M())`: 16, 32 and 48 links each report one "result type
cycle involving `M`" in about a second, and 64 links in 2.3 s of user time (53 s before); 130 links take 46 s and
report four errors: "generic instantiation nested too deeply (polymorphic recursion?): B1[T].M names B2[T].M, and so
on through 128 levels" at B1's M, "undefined: M" at two of the last links' calls, and "generic instantiation nested
too deeply" at B128's declaration.

### A generic type's method cut at the nesting bound has no test, and on a variable declared before the type still reports "undefined": `var V Bx[int8]` above `type Bx[X any] struct { x int }`, `_ = V.A()` — 🟡 IN PROGRESS (claimed 2027-01-01, work-7/session ff6d76c5, self-drive batch 3, both parts; user: "yes, take them as a self-drive"), decided 2026-12-31 (the test: (a), a `.error` line that must not match), then (minor: an extra, wrong diagnostic for an invalid program) (split 2026-12-30, work-7, from the done entry "A method whose result type's length calls it through a growing instance of its generic type reports "undefined" beside the nesting errors: `func (b Bx[X]) A() [len(Bx[*X]{}.A())]X`", binate `b3302c342`)

With `type Bx[X any] struct { x int }`, `func (b Bx[X]) A() [len(Bx[*X]{}.A())]X` and `Bx[int8]{}.A()` in main,
binate `b3302c342` cuts A's instance at the bound as a generic function's (resultsAloneCut), so the call has the
error type and only the nesting errors are reported; probed, its three sibling forms (the composite literal's
address, two methods reading each other so, a generic function's result) give no "undefined" either.  NEEDS DECISION
-- the test: the four forms each overflow the unoptimized check unit-test binary at the 128-level cut (entry "A
128-level chain of instantiations worked out one inside another can still overflow the stack"), and a conformance
`.error` file can only require an error, not forbid one, so no test fails without the fix.  Options: (a) a `.error`
line form that must not match (`!undefined`) in conformance/run.sh; (b) make the nesting bound a variable a unit
test can lower; (c) wait on the stack entry's fix and test at 128 levels.

Decided 2026-12-31 (user: "8: (a)"): (a) -- a `.error` line form that must not match (as `!undefined`) in
conformance/run.sh's `.error` check, documented in its header and help, then conformance tests of the four forms, each
requiring the nesting error and forbidding "undefined".

Still open (a review of the fix, 2026-12-29): with the variable declared before the generic type (`var V Bx[int8]`
above `type Bx[X any] ...`), `var W [len(V.A())]int8`, `var W = V.A()` and `_ = V.A()` in main each still report
"undefined: A" beside the nesting errors; with V after the type, none does.  V's instance is built before Bx's
methods are collected; once they are, Bx is of an infinite family, and the back-fill (backfillInstantiationMethods)
reports the instance where it was first named and gives it none of its methods, so A's selection meets a struct with
no member A (check_expr_access.bn's no-member tail, errNoMember).  Fix: a method the generic declares, selected on
an instance with concrete arguments of a generic in an infinite family, is of the error type with nothing more
reported -- the instance's own error reported at its NamedAt (errInfiniteInstantiation, unless reported there
already, since the selection can come before the back-fill).  Its test meets the same 128-level overflow, so it
waits on the decision above.

### An infinite family's error is reported once for each of the 128 instances the nesting cut formed when a length reads a method of an instance formed before the generic: `var V Bx[int8]`, `var W [len(V.A())]int8` above `type Bx` — 🔴 OPEN (minor: an error flood; found 2027-01-01, work-7, self-drive batch 3, probing the entry above)

With `var V Bx[int8]` and `var W [len(V.A())]int8` above `type Bx[X any] struct { x int }` and `func (b Bx[X]) A()
[len(Bx[*X]{}.A())]X` (its body `var r [len(Bx[*X]{}.A())]X; return r`), main (binate `39c8c3d2a`) reports 132
errors: the nesting bound's "Bx[int8].A names Bx[*int8].A, and so on through 128 levels" at A, "undefined: A" at
the length (the entry above, being fixed in the same batch), Bx[int8]'s "names infinitely many instantiations" at V,
the type's "nested too deeply" -- and "generic instantiation Bx[*int8] names infinitely many instantiations", and so
on through Bx with 128 `*`s, each at the `Bx[*X]{}` in A's result.  W's length resolves A's result for Bx[int8]
concretely, one level inside another to the cut, forming each instance before Bx's methods are collected; the
back-fill (backfillInstantiationMethods) then reports every concrete instance of the infinite family at its NamedAt.
With `var U = V.A()` or `_ = V.A()` in place of W, or with the type declared first, the family is reported at most
twice.  Expected: one report for the mistake -- the instances formed inside the generic's own signatures, which
no program line names, are covered by the family's error at the instance the program names (V's).

### A `.bni`'s generic type's two methods whose result types read each other name the first in their cycle, whatever reads them — ⏸ BACK-BURNERED (2026-12-15, work-3, self-drive batch 5: traced, matching the `.bn` needs the `.bni` to check its generics' methods abstractly or a naming rule, see the last paragraph); was 🔴 OPEN (minor: which member a reported cycle names; found 2026-12-11, work-6, validating self-drive batch 3, which has not landed)

With `type Box[X any] struct { a [2]X }`, `var B Box[int]`, `func (b Box[X]) A() [len(B.C())]X { ... }`
and `func (b Box[X]) C() [len(B.A())]X { ... }`, a `.bn` names the cycle where two plain functions' is (with
batch 3): `C` when a constant reads `B.A()` or nothing reads them, `A` when a variable's length reads it.  A
`.bni` (an importer loading it) names `A` in all three; a `.bni`'s plain and generic functions name `C`, `A`,
`C`.  Its methods go through the `.bni`'s method entries (instanceEntryResult, entryReentered in
check_instance_method_head.bn), which report the member read again.  Fix: report the member functions' cycles
name, as the `.bn` path does.  Test: TestMethodCopyDemandDuringCopy's `back, .bni` case pins `A` at line 5; it
would move to `C` at line 6.

Notes (2026-12-15, work-3, self-drive batch 5, no code written).  Still so on main at binate `68e00e8be`: the `.bn`
names `C` with a constant, a variable or nothing reading `B.A()`; the `.bni` names `A` in all three; a `.bni`'s plain
and generic function pairs now name `C` in all three.  A cycle is reported at the member re-entered
(resultReentered, entryReentered), the first one resolved alone.  The `.bn` names C because its by-name walk checks
the generic method A's own declaration abstractly first (MethodsDefining, check_by_name_methods.bn), so A's head
frames C first and C is re-entered.  A `.bni` checks no generic's declaration abstractly (bniCopiesLater's doc), so
A is framed first: a constant or variable of the `.bni` reading `B.A()` reaches A's entry (bniLaterMethodEntry ->
instanceEntryResult); with nothing reading them, copyBniInstanceMethods copies A, whose `B.C()` copies C on demand in
full (bniLaterMethodEntry and uncopiedMethodEntry refuse C's entry while the instance's methods are being copied --
so a chain of methods' results is not resolved again for each method copied), and C's copy reads A by head
(copyingMethodEntry), framing A first.  So making the `.bni` name C needs either (a) the `.bni` to check its generic
types' methods' declarations abstractly, as the `.bn` does -- a large change, which bniCopiesLater's doc says a `.bni`
lacks -- or (b) a rule naming one member whatever the reading order (the one declared first, say), for the `.bn`
too: a decision, moving the `.bn` tests' expected positions as well.  Probes: the session scratch's a5/e3966
(probe.sh; not durable).

### A `len` operand in a generic's field length is checked in full when an instance is built, so a constant it does not need makes a false cycle: `type GY[E any] struct { a E; b [len(GA[[K]uint8, E]{})]int8 }` — ⏸ BACK-BURNERED (2026-12-16, temp-5, self-drive batch of 12: traced, a first fix broke other bound follows, see the last paragraph); was 🔴 OPEN (minor: a valid program rejected; found 2026-12-11, temp-5, the second review of the self-drive batch's bound `len` follow; pre-existing, main the same)

With `type GA[E any, F any] [sizeof(F)]E`, `type GY[E any] struct { a E; b [len(GA[[K]uint8, E]{})]int8 }`, `type A
struct { y GY[int32] }` and `const K = 16 + len(GA[[K]uint8, GY[int32]]{})`, K is 16 + sizeof(GY[int32]) = 24 -- b's
length is sizeof(int32), which reads no K -- but bnc reports "constant definition cycle involving `K`", on main and
with the self-drive batch.  K's head chain follows GA with GY[int32] bound (lenChainInstance), whose layout needs
GY[int32] built, and the instance's build is likely to evaluate b's length by checking the operand `GA[[K]uint8,
int32]{}` in full -- the literal's type resolved, `[K]uint8` with it -- which reads K, being found; the head chain
alone, as a constant's length reads it, would not.  Not traced: confirm where the build reads K (an instrumented bnc
on the program above).  Fix, if so: evaluate a field length's `len` operand along its head chain in an instance's
build as a constant's is (lenChainType), resolving it in full only where the chain does not reach the length; test:
this program (K 24) in check's tests, in a `.bn` and a `.bni`.

Back-burnered 2026-12-16 (temp-5, self-drive batch of 12).  Traced: the instance's build does not check the operand
in full.  K is read while A is collected: building GY[int32] for A's field (buildNewInstance) first resolves GY's
own declaration abstractly (resolveGenericTypeDeclAbstract), whose b reads `len(GA[[K]uint8, E]{})` with E standing
for itself, and followBound (check_len_chain_follow.bn) gives up on a bound type argument naming a type parameter
(typesNameTypeParam: nil, the instance resolved in full), so `GA[[K]uint8, E]` is resolved in full and `[K]uint8`
reads K, being found.  A first fix -- followBound following the generic's declaration over such type arguments
(lenChainGenericDecl with the bound types, a length dependent on a type parameter accepted) -- made the program
compile in a `.bn` (K 24) but not in a `.bni` (still K's cycle), and broke three of check's tests:
TestBoundFollowNeedingConstraint ("result type cycle involving `G1` (in G1[F, U], ...)"),
TestBoundFollowHoldingInstanceInProgress ("cyclic type definition involving `S`" where GA's is pinned), and
TestLenChainLayoutChainOfGenerics, which did not finish within the package run's 50 minutes (not traced; a chain of
generics followed again at each level is likely).  A fix needs the follow over type parameters to keep a
constraint's need (chainNeedKept) and an instance being built as followBound's other paths do, to keep each
generic's follow (as keepInstanceChain does over concrete types), and the `.bni` path traced too.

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

### A type argument that does not satisfy its constraint cascades into the instance's body: "cannot access field on this type (in G[int], ...)" — ⏸ BACK-BURNERED (2026-12-08, work-6, self-drive batch 2: waits on the decision in "A type parameter whose constraint is a mistake cascades"); was 🔴 OPEN (minor: extra diagnostics for an invalid program; found 2026-12-07, work-6, review of the type-parameter-over-a-mistaken-constraint change; pre-existing)

`interface Getter { Get() int }`, `func G[U Getter](u U) int { return u.Get() }` and `_ = G[int](1)` report "type
argument int does not satisfy constraint Getter" at the call, then "cannot access field on this type (in G[int],
instantiated at ...)" at `u.Get()`: the instance's body is checked (checkFuncInstance, check_instance_body.bn) with U
as int, which lacks the Get the constraint promised.  An instance whose type argument missed its constraint stands for
that mistake.  Fix: such an instance has its signature alone judged again (rejudgeInstanceSignature), as an instance
of a generic whose body check failed does -- a generic type's method instances too -- with a unit test of a function
and of a generic type's method.

Back-burnered 2026-12-08 (work-6, self-drive batch 2), not started.  Skipping such an instance's body hides what only
that instance would show while the miss stands -- the policy question of "A type parameter whose constraint is a
mistake cascades" (its option (a), BodyErrs extended), which the user has not decided; the answer there applies here.
Mechanism to work out: whether an instance's argument missed depends on the view (impls visible) its class is checked
in, and on misses deferred past collection (constraintMissDeferred), so the body check (checkFuncInstance,
checkInstanceMethod) needs the miss as judged for its class -- a DeclMisses-like record per instance and view, or the
constraint judged again there (checkInstantiationConstraints's resolution of a constraint copy under the arguments).

### A `len` nested in a headless operand reads its variable's named array type's length, while naming the variable reads none: the spec does not tell the two apart — 🔴 OPEN, DECIDED 2026-12-08 (user: "Inner len's needs count", option (a) below: a spec sentence, no code change); was 🔴 NEEDS DECISION (found 2026-12-03, temp-5, review of docs `6ba9919`; binate main `6580e372e`)

With `type T [K]int` and `var V T`, `const K = len(h(func() int { return len(V) }).arr)` is "cyclic type definition
involving `T`", while `var b = V; return 0` in the same body gives 3; with a local, `var a T; return len(a)` is the T
cycle and `var a T; return 0` gives 3.  decl.const.acyclic and decl.var.type-acyclic say a headless operand needs
"the type of each variable ... it names": read as the type's declaration only (as a signature needs only a named
type's declaration, the user's decision of 2026-11-01), both are valid; read as its definition, both are cycles.  The
checker checks the operand at once, so the inner `len(V)` reads T's array, as a `len` does.  Options: (a) the spec
says the needs of each `len` inside a headless operand are the operand's too (the checker's behaviour; no code
change); (b) such an inner `len` needs nothing for the outer value, and the checker reads only what the outer
`len` needs (a change: the body's own `len`s would be checked later, as a head's arguments are).  Recommended: (a).

### A chain of aliases over containers of the next (`type S0 = @[]S1`) is checked in time quadratic in its length — ⏸ BACK-BURNERED (2026-12-10, work-1 self-drive batch: see the last paragraph); was 🟡 IN PROGRESS (claimed 2026-11-23, work-1; user: "Yes, add it to the list") 🟢 LOW (compile time; found 2026-11-23, work-1, review of the unsafe_cast retype change; pre-existing)

checkDeclsEmbedding's requireSizedType walks each alias declaration's whole type, and an alias over a container of
the next alias is a type as deep as the rest of the chain, so the opaque rules (rulesSigsStep,
partsPointToOpaqueEmbedding / pointsStep) and requireFittingParts take time linear in that depth for each
declaration.  The kept sized aliases (check_sized_kept.bn, binate `18aa10c40`) stop only at an alias reached
through alias and readonly links from the top, not at one inside a container.  Valid chains reach 1,024 levels
(type.named.depth): 250 links 0.09 s, 500 0.22 s, 1,000 0.79 s (user CPU, current main's checker); past the cap
each declaration is reported too deep after the same walks (4,000 links 13 s).  Fix: let these walks stop at a
kept alias anywhere in a type, which needs the kept answers per view and frame the opaque walks take (pointsStep,
rulesSigsStep).

Back-burnered 2026-12-10 (work-1 self-drive batch): a valid chain of 1,000 links compiled at native -O0 with a bnc
built from binate main `c6ed2bf63` spends about 18% of its samples checking (requireSizedType's opaque walks) and
about 75% in the native backend, most of that on symbol names: a nested type's destructor and other symbols spell
the whole type (`..._dtor_ms_elems_ms_ms_ms_...`, one `ms_` a level), so main.o is 16 MB, 15.4 MB of it 10,028
names up to 3,045 characters, and hashing, sorting and writing them grows with the square of the chain too.  The
1,024-level cap bounds both terms for a valid program (about 3 s at 1,000 links, timed on a loaded machine).  The
checker fix above is intricate for that bound; the other ways are a configurable limit that fails early (the
user's suggestion for degenerate inputs, 2026-12-10, on the clang -g ring) and, for the names, a mangling that
refers back to a repeated part -- a design question.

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

### A method call in a `len` operand on a receiver the check rejects also reports a constant cycle — 🔴 OPEN (its `**T` item done: binate `55c307324`) (minor: misleading diagnostics; found 2026-11-28, temp-5, review of plan-placeholder-reads.md step 2's stage (b); reproduced on binate main `2a8626bea`; pre-existing)

With `type T struct { z int }` and `func (t T) m(x int) [3]int`:
- `const K = len(u.m(K))` with u undefined reports "undefined: u" and "constant definition cycle involving `K`";
  with `var pp **T`, `const K = len(pp.m(K))` reports "m: a method's receiver is looked through one pointer level
  only; dereference it first" and the same cycle.  The call has no head, so the constant walk takes its argument K
  as K's dependency, and the cycle it reports follows from the receiver's error.
- With `var iv *I` and `interface I { M(o Self, x int) [3]int }`, `const K = len(iv.M(nil, K))` reports the error
  for a method whose signature names Self called through a value, and "constant definition cycle involving `K`";
  the variable form (`var V [len(iv.M(nil, len(V)))]int`) reports only the first (found 2026-12-07, work-1, review
  of the interface-method `len` head change).
Fix (to design): no cycle report from a dependency the value's own error already accounts for.  Test: none yet.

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

### bnfmt formats a statement of nested builtins ~1.7x slower since binate `1b6d3ed64`, and two format tests cut the single-VM unit shards at 30 min — 🔴 OPEN (partly fixed by binate `e17fb7a1d`; major: a red CI lane until the shards fit; found 2026-12-09, work-3, reading CI)

Since binate f2053194c (2026-12-08) the format part of one builder-comp-int and one builder-comp-comp-int unit
shard took 728-1048 s, where every part took 5-30 s through a54a0d888 (unit runs 48116560100 to 48221260079); in two
of those four runs a shard was cut at its 30-min cap.  TestStableReadBackTwice (314d16118) formats one statement
nesting make_slice / box / len / __c_call / bit_cast / unsafe_index / cast / unsafe_cast about 15 deep, two of them
casting to function types; a bisect put its slowdown at binate `1b6d3ed64` ("bnfmt: a builtin's type and value
operands lay out as a call's arguments", 2026-12-04).  binate `e17fb7a1d` shares the renderings of layouts read back
above a function type: the statement takes 0.44 s of user time natively against 1.93 s, and 0.26 s at
`1b6d3ed64`'s parent (medians of 8 interleaved runs); the test takes 68 s in a single-VM unit run here, against 594 s.
What is left:
1. The statement's 0.44 s against 0.26 s: the stability check past STABLE_LIST_DEPTH, which an element holding a
   function type keeps (holdsBlock, print_deep.bn).  Taking function types out of it changes that statement's
   layout, so the change is a layout decision as well as a speed-up.
2. TestDeepBuiltinsGrowSlowly (acb242aca, no function types) takes about 30 s on the single VM; `e17fb7a1d` does
   not touch it, and whether `1b6d3ed64` slowed it is not checked.
3. Answered 2026-12-11 (work-3): in unit run 48736229042 (at `add32e6d9`) pkg/binate/format took 22 s in the
   builder-comp-int shard that took 594 s before; the shards over their caps there are cut in check's part (the
   slow-lanes entry "CI red: the slow lanes hit their job time limits").

### bnfmt: a rendering shared by shape can differ from a fresh one -- a cached rendering does not see an override under its node set after it was rendered — 🔴 OPEN (minor: a layout read back can depend on what was rendered before it; found 2026-12-10, work-3, validating the nested-builtins slowdown fix; pre-existing, main has it)

A fill decision that takes a read-back layout records an override for its node and place, per reading back
(setOverride, print_reread.bn), which later renderings there print (printOverride).  But a rendering kept before the
override was set -- in a reading back's node-keyed cache (rf.cache), or shared by shape among readings back
(print_reread_shape.bn, shapeRenders) -- holds the node's text from before, so a rendering read from a cache can
differ from what the node renders as afresh, and what a reading back prints depends on the order things were
rendered in.  Found with a debug build (not landed): at each shared-shape hit in renderExposedAt it renders the node
again with shapeOf turned off (passing the same trialRequest) and records both texts when they differ; it does not
check node-keyed hits, nor a reading back that matches its element's shape and renders as the element does
(sameShapeAs).  On main it flags 1 of the 11,472 files of five bnfmt-check corpora (gen, genb, fuzz, p-cmt, rv):
corpora.sh's `gen` file g9_147.bn, a cast of a string run, all within one reading back.  With function types
shared in comment-free shapes (the slowdown fix) it flags 6 of 1,390 probe files with function types in deep nests:
5 within one reading back, where the node-keyed cache returns the same text, and one (a cast of `*func(T, x, int)
int` holding a bit_cast, shared from reading back the cast element into reading back the call around it) across
readings back, which sharing adds.  With the overrides hidden in the fresh rendering none of them is flagged.  No
file formats differently for it in any corpus, nor in some 600 a review built around those files (each
statement checked against itself formatted alone) -- the stability decisions absorb it -- but nothing guarantees
that.  In readings back with comments a function type keeps a shape of its own (writeTypeShape's TODO points here):
shared there, 45 of those probe files were flagged, one pair from a gap in the comment shape (a comment after a
single result's `(` and one before a bare result spelled alike; the results' `(` among the span's positions fixes
that); whether the rest are this overrides case is not checked.  Fix: to design -- e.g. setOverride drops the
cached renderings of the nodes around the one it overrides (in its reading back, and shared ones made from it), or
a kept rendering records the overrides it read and is not reused where another applies.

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

### bnfmt formats some lists differently a second time: a nested list's closing comment, and results with a line comment after a wrapped parameter list — 🟡 IN PROGRESS (claimed 2026-12-08, temp-4, self-drive batch; user: "yes, and take care of them in self-drive mode") 🟢 LOW (found 2026-12-08, temp-4, a review's fuzzing of the type-parameter fill; main the same)

- A list nested in a list, its outer closing comment after a trailing comma: inside ten nested `if x {` blocks, `var v
  Gx[Gx[int, any], G<39 x>[/* c<38> */ T /* c73 */, Tx] /* c75 */] // c<60>` first formats to `T, /* c73 */ Tx], /*
  c75 */` / `] // ...` -- the inner list breaking after its opener's comment, the outer closing comment not fitting
  before the `]` with the tail -- and a second time to `T, /* c73 */` / `Tx] /* c75 */] // ...`.  Where a closing
  comment goes is decided by whether it starts its line (closerBreakTail, writeGapComments, by OwnLine), which the
  first format changes.
  Tried (2026-12-08, temp-4, not landed): counting the block comments after the comma only where a line comment
  ends them on one line, and none where the first would go on to a line of its own (deciding as writeGapComments
  does).  A review found 10 generated inputs that then formatted differently a second time, as `var x
  Gxxxxxxx[aaaaaaaa, bbbbbbbbbb, cccccccc, /* <b×80> */ /* c */ // l` / `]`: the rule saw the first block comment
  fit after the item, closerBreakTail still counted the whole run, and writeGapComments, which keeps a run together
  only where it fits at the continuation indent, split it, so a second format found `/* c */` on a line of its own.
  Two more rules of that kind failed alike.
- Results with a line comment in them after a wrapped parameter list: `func f<n×26>(<a×16> int, <b×20> int,
  <c×16> int, <d×12> int) (Gxxxxxxxx[T<x×80>, // l` / `int], error) {}` first formats with the results broken
  after their `(`, one a line, and a second time keeps `(Gxxxxxxxx[` after the `)`: the results' own layout is
  decided from how the source wrapped them.
Fix: decide where a closing comment goes by simulating writeGapComments on the comments after the item at the
continuation indent, so the measure and the writer cannot disagree; for the results, a measure of their layout that a
first format does not change.  Repros: as written above (the first also as session scratch rev_c1/r2/p/nest2_2537.bn,
not durable).

### bnfmt: what the non-idempotence work left open: a right-hand side's type arguments — 🟡 IN PROGRESS (claimed 2026-12-02, temp-4; user: "go ahead and take on the 30 LOW bnfmt entries") 🟢 LOW (found 2026-10-23, temp-4, landing binate `ae0e0a63c`; pre-existing)

pkg/binate/check/check_instances.bn's right-hand side `table.NewTable[…](…)` will wrap its type arguments inline (`…,
instanceDeclHasher,` / `instanceDeclEq](`) at the next CHECK_TOOLS bump, where it moved to a continuation line only
because its inline form ran a byte past the cap; giving right-hand sides the fill measure's first-line rule instead
changes 330 tree files.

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

### bnfmt's type-parameter fill puts a block comment in an empty `()` after a deeply broken constraint past the cap — 🔴 OPEN 🟢 LOW (found 2026-12-08, temp-4, validating binate `c4fa55e40`, which made it 103 wide where main fit it in 100)

A function whose `(` follows a type-parameter constraint broken four tabs deep, with a block comment inside its empty
`()`, prints a line six tabs deep holding the comment, the `)` and the results, 103 wide (one input of the fill's
fuzz set).  With comments inside the `()`, emptyParamsTail reserves only a line comment glued to the `(`, as a block
comment there can go to the next line -- and where it does, nothing makes room for that line.  A fix would measure
the line the comment then goes on, from its indent, and wrap the type parameters for it where it does not fit.
Repro: not kept; build one from the shape above.

### bnfmt formats some parameter-list types differently a second time, or past the cap, around comments, structs and calls in array lengths — 🟡 IN PROGRESS (claimed 2026-12-02, temp-4; user: "go ahead and take on the 30 LOW bnfmt entries") 🟢 LOW (found 2026-11-24, temp-4, the reviews of the parameter-list width change; with binate `de0af0686`; the user: "File them, land without (Recommended)")

Of 17,216 generated files, binate `de0af0686` formats 9 differently a second time that its parent did not, and
leaves 7 a line past the cap that its parent kept in; not yet reduced but by shape:
- 3 signatures whose struct result the source wrote on one line (`func f(nnnnnnnnnn Box[Aaaa, Bbbb]) struct { a <70
  A's>; b int } {`): fixed by binate `28f4341b1`;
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

binate `28f4341b1` (the room a struct result gets after the `)`, measured where the list puts the last parameter)
left these on more lines than its parent's stable layout, each stable and within the cap (of 1,785 generated
signatures at 10,707 struct widths):
- 102 with a block comment before the `)`: the measure leaves out the comment, and the list's putting the `)` on a
  line of its own after it, so `func f(nnnnnnnnnn Box[Aaaa, Bbbb] /* c */) struct { a <70 A's>; b int } {` puts the
  struct over lines, where the parent printed `func f(nnnnnnnnnn Box[Aaaa, Bbbb], /* c */` / `) struct { a <70
  A's>; b int } {`;
- 78 with nested type arguments or a nested function type in the last parameter: its rendering laid out by width
  alone (layOutByWidth) moves the inner list whole to a continuation line where the list breaks inside it, so the
  measure lands the `)` further right than the list prints it; `func f(nnnnnnnnnn Box[Aaaa, Box[Cccc, Dddd]])
  struct { a <67 A's>; b int } {` puts the struct over lines, where the parent printed `func f(nnnnnnnnnn
  Box[Aaaa, Box[Cccc,` / `\t\tDddd]]) struct { a <67 A's>; b int } {` (99 bytes);
- to discuss with the user (2026-12-09: "we'll discuss this afterwards"): 359 function literals in a call's
  arguments, at the struct widths where the parent wrapped the literal's type arguments and its struct line ended
  at 99-100 bytes (`call(xx, func(nnnnnnnnnn Box[Aaaa,` / `\t\t\tBbbb]) struct { a <67 A's>; b int } {`): the
  literal keeps its parameter on one line and puts the struct over lines, after `call(xx, ` as a later argument,
  moved to a line of its own as the call's only or first one (`callxxxx(` / `\t\t\tfunc(nnnnnnnnnn Box[Aaaa,
  Bbbb]) struct {`); as an assignment's right side it is unchanged.  The move is the call's fill
  (fitsPlacedOrMoved), which moves an element whose moved rendering gets more on its first line: moved, the
  literal's type arguments would wrap two tabs further in and end the struct line 1-2 bytes past the cap, so the
  measure puts the struct over lines there.  Why a later argument, kept after `call(xx, `, puts it over lines is not
  looked at yet.  And 96 with a struct, or a function type with a struct result, as the last parameter, whose
  struct now goes over lines so that the results follow `})` on one line (`func f0(nnnnnnnnnn struct {` / `\ta int`
  / `\tb int` / `}) (Box[<77 A's>, Bbbb], int) {`), where the parent kept it on one line and broke the results
  onto a continuation line (`func f0(nnnnnnnnnn struct { a int; b int }) (` / `\t\tBox[<77 A's>, Bbbb], int) {`).
Pre-existing, the parent the same: sigTailLen's fallback (print_sig.bn), for results that cannot follow the `)` on
its line, measures none as the comments before the `{` and leaves out what follows them (`after`), since
printSigResults writes no tail for none (latent: only a line already past the cap reaches it).

### bnfmt formats some deep nests of slices differently a second time, around a high bound's break after its `:` — 🔴 OPEN 🟢 LOW (found 2026-11-23, temp-4, the review of the slice low-bound break; pre-existing, main before binate `303dc49d1` the same)

Two of that review's fuzz files format differently a second time, with main's bnfmt and the ones before binate
`303dc49d1` and `fd4f3a7fd` alike.  In the one below (reduced from the first, 927 bytes) the first format puts a
slice's high bound on a continuation line after `])]]:` (`(qqq… +` below it) and the second keeps it after the `:`
(`])]]:(qqq… +`), the operands below moving two tabs deeper.  Cause (2026-12-08, temp-4, which unclaimed the entry):
the first format splits the high bound's string literal to make room for the selector chain after it (`"sssssssss…"`
/ `"s"`, a one-character last part, kept by decision), and the second reads the split back as a run its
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

### Sites of the `len` operand's result keeps that no test reaches -- main's and the whole-result keep's -- are to be tested or removed together — 🔴 OPEN (filed 2027-01-01, work-6, user: "Keep, file family (Recommended)": the two changes land with the sites as they are, their messages naming them)

Revert checks of binate `25a017f43` (the whole-result keep) and `d9945fe21` (the `.bni` by-result change), each
site reverted alone against check's full suite, found these sites no test fails without, and the same check of
their counterparts on main (at binate `4653c00de` with the two changes) found more:

- The whole-result keep: keepInstanceWhole's refusal of a result that read a placeholder (placeholderSince) and of
  any made while a generic's type parameters stand for themselves (AsThemselvesFrom), and closeWholeScope's cut of
  the build scope (check_instance_whole.bn).
- The `.bni` change: bniResultKept serving a chain read with a kept whole result, at its six reads (bniChainResult's
  two, pushBniResultFrom and startBniResult in bni_len_chain.bn; the gates' in check_len_var_gate.bn and
  check_len_var_gate_recv.bn); bniWholeInstanceResult's return for a type argument in error; bniWholeResult's
  skipDemand return (bni_call_result.bn); the step resolving a whole read's callee whole (resolveBniResultAlone with
  `!k.whole`, bni_len_chain.bn).
- Main's: keepInstanceChain's placeholder refusal and the batch instance result's return for a type argument in error
  (check_len_chain_generic.bn); the entry chain keep's placeholder refusal (check_entry_result_order.bn); the `.bni`
  chain resolution's skipDemand return and the `.bni` chain keep's placeholder refusal (bni_len_chain.bn); the head
  scope's cut (check_var_head.bn); a batch's kept whole result serving a chain read (resultKept,
  check_by_name_results.bn) -- without it the suite passes but takes 1592 s against about 270 s, so it is reached,
  for time alone.

For each: find a program that needs it (a missed error, a wrong constant, a false cycle, a time) and add its test, or
show it does nothing and remove it -- probing the forms its own doc names, and types whose inner parts read back.  A
refusal of a placeholder's result or a scope's cut kept by mistake is a wrong constant or a missed error once a
program reaches it, so these are not to be removed on probes alone.  Revert scripts: the session scratchpad's rv3.py,
rv4.py, rv5.py (not durable).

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

### `std/math` has no infinity or NaN constants: `math.Inf(sign)` and `math.NaN()` are functions — 🔴 OPEN (minor: a library gap; filed 2026-12-10, work-6, at the user's request, with the float constant decision)

`ifaces/stdlib/pkg/std/math.bni` declares `func Inf(sign int) float64` and `func NaN() float64`, so neither can
initialize a constant.  Once a typed float constant can hold an infinity or a NaN (the float constant change on "A
float constant past its type's largest finite value": a typed float constant's arithmetic is IEEE at its type, and a
`bit_cast` of an integer constant makes any value), the package can declare them as constants, for example
`bit_cast(float64, cast(uint64, 0x7FF0000000000000))`.  Open: their names (`Inf` and `NaN` are the functions'),
whether float32 forms are wanted, and whether the functions stay.  Needs the float constant change on main first.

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

### examples: `files` and `errors` pin os's old error text (`open: not found`) — 🔴 OPEN (minor: an expected output to update at the examples' next bnc bump; found 2026-12-09, work-3, landing self-drive batch 3)

pkg/std/os errors name the failing path since binate `7e74302de` (`open /tmp/x: not found`).  The examples repo
builds with its pinned bnc (BUILDER_VERSION bnc-0.0.17), whose stdlib predates it, so nothing fails today; at the
first bump past it, files/tests/expected.txt (`message [open: not found]`) and errors/tests/expected.txt (`reading
/definitely/not/here.conf: open: not found`, and the chain's `[open: not found]`) change.  The errors example wraps
the error with its own `reading <path>`, so it will print the path twice: update the expected outputs, and have the
example wrap with something the error does not already say.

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

### `readonly T` does not satisfy T's constraint, though `readonly int` satisfies `int`'s — 🔴 NEEDS DECISION (found 2026-10-16, work-6, review of the Self-constraint proposal; reproduced; pre-existing)

Inside `func f[T lang.Orderable](t T)`, `g[readonly T](r)` (for `func g[U lang.Orderable]`) is rejected ("type
argument readonly T does not satisfy constraint Orderable"), while `g[readonly int](x)` is accepted: the
concrete-type arm of typeSatisfiesConstraint matches impls with Identical, which strips `readonly`, and the
type-parameter arm tests `t.Kind == TYP_TYPE_PARAM` without peeling it.  Decide whether `readonly T` satisfies T's
constraint (then that arm peels `readonly`, and a `Self` arm does the same), or whether `readonly int` stops
satisfying `int`'s.  The `Self` arm (binate `2aaeb6013`) peels no `readonly` either, and gen.satisfy's text (docs
`5ba93bd`) says only a parameterized impl can match a type built from type parameters or `Self`, which reads as
`readonly T` never satisfying: revise both with the decision.

### REPL: an impl typed again with fewer interfaces replaces the parked one -- `impl *Crate : Namer` drops a parked `impl *Crate : S0, Namer` — 🟡 IN PROGRESS (claimed 2027-01-01, work-7/session ff6d76c5, self-drive batch 3; user: "yes, take them as a self-drive"), decided 2026-12-31: (b) (split 2026-12-30, work-7, from the done entry "REPL: an impl listing several interfaces silently drops a parked impl that shares one of them", binate `3fca98e64`)

With `interface Namer { Name() int }`, `interface S0 { A() int }`, a `Crate` with S0's method and not Name, and
`impl *Crate : S0, Namer` parked on Crate.Name, typing `impl *Crate : Namer` drops the parked impl: binate
`3fca98e64` replaces a parked impl when either impl's interfaces contain the other's (replacesParked), so a subset
typed again replaces it as a superset does, as the regroup tests read it ("the impl typed again without Namer",
check_pending_regroup_test.bn).  An impl sharing only some of the interfaces keeps both parked.  A review noted that
bnc accepts both impls in one package, so the dropped impl is the done entry's symptom in this direction.  Options:
(a) keep it (a subset typed again is an edit of the parked impl), as landed; (b) only an impl listing every
interface of the parked one replaces it, and the regroup tests keep both.

Decided 2026-12-31 (user: "9: (b) is fine."): (b) -- only an impl listing every interface of the parked one
replaces it (replacesParked); one listing fewer parks beside it, and the regroup tests keep both.  bnc accepts both
impls in one package (probed 2026-12-31 on main `39c8c3d2a`: `impl *Crate : S0, Namer` and `impl *Crate : Namer`,
and the program runs).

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
