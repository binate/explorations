# Plan: a comprehensive x86-64 assembler

Tracked by the claude-todo.md entry "bnas x64 → ELF: typical integer programs LANDED; SSE/exotic-addressing remain"
(the x86-64 parser coverage, claimed 2026-11-11, work-2).  User (2026-10-18): do it after the TLS operators
(plan-tls.md stage 3, complete 2026-11-11).

## Where it starts (2026-11-11)

- `pkg/binate/asm/parse/x64*.bn` (the text parser) knows ~35 mnemonics: mov, movabs, lea, add / sub / and / or /
  xor / cmp, test, shl / shr / sar, imul (2- and 3-operand), push / pop, inc / dec / neg / not, div / idiv, jcc /
  jmp / call (direct, register, memory), ret / retn (with imm16), nop, syscall, cqo, cdq, ud2, int3, int, and the
  prefixes written as instructions (data16, rex64, the segment names).  Operands: registers, immediates
  (`offset sym`, the thread-local offsets), memory with base / index / scale / displacement, a symbol, `rip`,
  segment overrides, the displacement before the brackets, several bracket groups (TLS stage 3d).
- `pkg/binate/asm/x64` (the encoders, ~70 functions) has what the native backend uses: the above plus setcc,
  movzx / movsx / movsxd, the one-operand mul / imul, multi-byte nops, rep stosb / stosq, four x87 loads / stores;
  `asm/x64/sse` ~90 SSE / SSE2 forms (moves, scalar and packed arithmetic, compares, conversions, shuffles,
  unpacks, pshufb).  The parser reaches none of setcc / movzx / x87 / SSE.
- Missing in both: adc / sbb, the rotates (rol / ror / rcl / rcr), shld / shrd, bt / bts / btr / btc, bsf / bsr,
  lzcnt / tzcnt / popcnt, bswap, xchg / xadd / cmpxchg / cmpxchg8b / cmpxchg16b, cmovcc, the string instructions
  (movs / cmps / scas / lods / stos at every size, rep / repe / repne), the lock prefix, enter / leave, loop /
  jrcxz, cbw / cwde / cdqe / cwd, lahf / sahf, the flag instructions, hlt / pause, cpuid / rdtsc / rdtscp, the
  fences, prefetch, BMI1 / BMI2 / ADX / MOVBE / CRC32, the system instructions (control / debug register moves,
  msr, iret, sysret, the descriptor tables, cli / sti, in / out), the rest of x87, most of SSE through SSE4.2 and
  AES / CLMUL / SHA, all of VEX (AVX, AVX2, FMA, F16C, the VEX-encoded BMI), all of EVEX (AVX-512), APX (r16-r31,
  REX2, the new-data-destination forms), AMX.
- Encoding fidelity gaps (claude-todo.md, the same entry): no accumulator short forms (`cmp al, 1` is 80 F8 01
  where clang has 3C 01; `test eax, imm32` F7 C0 where clang has A9), every jump to a known label is rel32 where
  clang relaxes to rel8 (so a label difference across a jump differs from clang's), no moffs forms (`movabs rax,
  [x]`), no CALL / JMP through `[rip + x@GOTPCREL]`, no 32-bit address size (`[eax]`, the 0x67 prefix; user
  2026-10-06: "Support it, later").

## What clang takes

clang's x86-64 assembler gates nothing by CPU feature (probed 2026-11-11, clang 22, `--target=x86_64-linux-gnu`
with no `-m` flags): `vaddps zmm0, zmm1, zmm2` (AVX-512), `add r16, r17` (APX), `tileloadd tmm0, [rax + rbx]`
(AMX), `pdep`, `sha256rnds2`, `mov cr0, rax`, `wrmsr` all assemble.  So unlike arm32 there is no feature model to
build: the target is "every instruction clang takes, with clang's encoding", gated only by the 64-bit mode
(instructions invalid in 64-bit mode — `aaa`, `pusha`, `into`, ... — rejected as clang rejects them).

## Proposed stages (each landed on its own, checked by a differential harness against clang)

As for arm32: each instruction class one commit, its operand combinations (valid and invalid: every register
class and width, REX-needing registers, immediates at and past their ranges, every addressing form, clang's
aliases and alternative spellings) compared with clang's bytes and relocations, the cases pinned as in-tree
goldens.  The encoders stay in `asm/x64` (exact: each emits the one instruction its operands name or sets an
error), split by class into sub-packages as they grow, as `asm/x64/sse` already is.

1. **The general-purpose instructions**, every one clang takes in 64-bit mode, sub-commits by class:
   - 1a. ALU completeness: adc / sbb; the accumulator short forms (clang's encodings); xchg; push of an
     immediate; cbw / cwde / cdqe / cwd; lahf / sahf; the flag instructions; the moffs forms of mov / movabs.
   - 1b. Shifts and rotates (rol / ror / rcl / rcr, by 1 / imm8 / cl), shld / shrd; mul and the one-operand imul,
     the two-operand imul with an immediate.
   - 1c. Bit instructions: bt / bts / btr / btc (register and immediate), bsf / bsr, lzcnt / tzcnt / popcnt,
     bswap.
   - 1d. cmovcc, setcc, movzx / movsx / movsxd (the encoders exist).
   - 1e. Atomics: the lock prefix (and which instructions take it), xadd, cmpxchg, cmpxchg8b / cmpxchg16b.
   - 1f. The string instructions at every size, with rep / repe / repne.
   - 1g. Control: enter / leave, loop / loope / loopne / jrcxz, hlt, pause, iret / iretq, int1, CALL / JMP
     through `[rip + x@GOTPCREL]`.
   - (Jump relaxation — a jump to a label within reach rel8, as clang's — is step 12 of
     plan-native-code-placement.md, an `asm/x64` feature there; not in this series.  User 2026-11-11.)
   - 1i. The VEX-encoded integer instructions (BMI1 / BMI2: andn, bextr, blsi, blsmsk, blsr, bzhi, mulx, pdep,
     pext, rorx, sarx, shlx, shrx), AMD's XOP-encoded TBM (bextr imm32, blcfill, blci, blcic, blcmsk, blcs,
     blsfill, blsic, t1mskc, tzmsk) and ADX, MOVBE, CRC32 — with the VEX and XOP prefix encoders stage 4 builds
     on.
   - 1j. The system instructions: control / debug register moves, rdmsr / wrmsr, cpuid, rdtsc / rdtscp, the
     fences, prefetch*, cli / sti, in / out, the descriptor-table loads and stores, sysret / sysenter / sysexit,
     invlpg, wbinvd, xsave / xrstor and the other state-management instructions.
   - 1k. The high-byte registers AH, BH, CH, DH (no REX allowed beside them): clang takes them
     wherever an 8-bit register goes (`mov ah, al`, `setne ah`, `movzx eax, ah`); the text parser
     rejects them everywhere ("'ah' is a register, which cannot stand in an expression"), and the
     operand model cannot express one — Reg 4-7 at SZ8 means SPL..DIL, with a forced REX.  Needs an
     operand form for them (and an error where a REX is needed beside one: `mov ah, r8b`, `mov ah,
     sil`, as clang's "can't encode 'ah' in an instruction requiring EVEX/REX2/REX prefix").  Found 2026-11-12
     by the 1d review.  Also the general-purpose forms the 1j2 mnemonic sweep found missing (user, 2026-11-18:
     "your recs for the placements seem fine"): `clr reg` (clang's alias of xor reg, reg), `inb` / `inw` / `inl`
     / `outb` / `outw` / `outl` with a port number (AT&T names clang takes in Intel syntax), the `mov.s` suffix
     (the swapped encoding) and `movnti`; and the general-purpose pseudo-prefixes `{disp8}`, `{disp32}` (the
     displacement's size) and `{rex}` (a REX prefix), which no mnemonic sweep can see (user, 2026-11-18: "yes (and
     yes)").  In two commits: 1k1 the high-byte registers, 1k2 the rest.
2. **x87**: every form clang takes (memory sizes, st(i) forms, the no-wait aliases).
3. **SSE through SSE4.2**, AES, CLMUL and SHA (extend `asm/x64/sse`); MMX (`emms` and the MMX register forms)
   and 3DNow!'s `femms`, which no stage had listed; and Key Locker's XMM forms (`loadiwkey`, `aesenc128kl` ..
   `aesdec256kl`), which wait for the parser's XMM operands (user, 2026-11-18: "your recs for the placements
   seem fine").
4. **VEX: AVX, AVX2, FMA, F16C** (`asm/x64/avx`): the 2- and 3-byte VEX prefixes, the 256-bit forms, gathers;
   and AMD's XOP vector instructions and FMA4, XOP-encoded (user 2026-11-16, below); the pseudo-prefixes
   `{vex}` / `{vex2}` / `{vex3}` (user 2026-11-18).
5. **EVEX: AVX-512** (asm/x64/avx's table, the prefix in asm/x64/evex; user 2026-11-25): masks (k0-k7, merging / zeroing), broadcast, embedded rounding and SAE,
   the compressed disp8*N, the 32 vector registers; the `{evex}` pseudo-prefix (user 2026-11-18).
6. **APX and AMX**: r16-r31 (REX2), the EVEX-promoted general-purpose forms (new data destination, no-flags),
   push2 / pop2, ccmp / ctest, cfcmov, the `{rex2}` / `{nf}` pseudo-prefixes (user 2026-11-18); the AMX tile
   instructions.
7. **32-bit address size** (`[eax]`, `[ebx + ecx*4]`, the 0x67 prefix; user 2026-10-06: "Support it, later").

## Decisions

- Scope (user, 2026-11-11: "All, staged (Recommended)"): every instruction clang takes in 64-bit mode, in the
  order of the stages above.
- Jump relaxation (user, 2026-11-11: "Leave it to code placement (Recommended)"): not in this series; bnas gets
  clang's short jumps when plan-native-code-placement.md's step 12 lands.
- `lock` (user, 2026-11-13: "Reject non-lockable (Recommended)"): with an instruction on the same line, `lock`
  needs a lockable one (add / adc / and / or / sub / sbb / xor / inc / dec / neg / not / bts / btr / btc /
  xadd / cmpxchg / cmpxchg8b / cmpxchg16b / xchg) with a memory destination, else an error, as GNU as; clang
  emits F0 before anything (`lock add rax, rbx`, `lock mov`, `lock nop`: #UD at run time).  A `lock` alone on
  its line emits F0, as clang and GNU (the next line cannot be checked).
- `rep` (user, 2026-11-14: "As GNU as (Recommended)"): rep / repe / repz / repne / repnz with an instruction on
  the same line takes only a string instruction (movs / cmps / scas / lods / stos / ins / outs), ret, nop without
  operands (pause), bsf or bsr (tzcnt / lzcnt), else an error, as are two repeat prefixes or one with xacquire /
  xrelease (GNU: "same type of prefix used twice"); clang emits F3 / F2 before anything (`rep add eax, ebx`).
  A rep alone on its line is its byte, as in both.
- String operands (user, 2026-11-14: "Reject (Recommended)"): an explicit operand of a string instruction must be
  the [rsi] / [rdi] it reads — es: alone on [rdi], any segment on [rsi] (ds: there emitting nothing, as clang);
  another register, a displacement or the two swapped is an error, where clang emits the plain instruction
  silently and GNU with a warning.
- `@GOTPCREL` (user, 2026-11-14: "In 1g (Recommended)"): the general `[rip + x@GOTPCREL]` memory operand, in any
  instruction clang takes it in, goes into 1g beside CALL / JMP, with clang's relocation per instruction
  (R_X86_64_GOTPCRELX / REX_GOTPCRELX, plain GOTPCREL when an immediate follows; Mach-O X86_64_RELOC_GOT /
  GOT_LOAD).  A GOT reference with an addend stays an error (user, 2026-11-14: "Keep rejecting (Recommended)",
  as the AArch64 GOT-addend decision of 2026-10-14; clang takes it, the slot's address plus the addend), which
  corrects this entry's first wording ("or an addend is written").
- A symbol in an INT / RET / RETF / ENTER immediate (user, 2026-11-14: "Accept as clang (Recommended)"): `int
  offset x`, `ret offset x`, `retf offset x`, `enter offset x, offset y` take it, relocated R_X86_64_8 / 16
  (Mach-O UNSIGNED of 1 / 2 bytes), as `mov al / ax, offset x` already are — a symbol defined elsewhere as an
  absolute constant is meaningful there.  Lifts plan-tls.md 3d2's deliberate reject of a symbol as an INT vector
  or RET's stack release.
- XOP (user, 2026-11-16: "TBM in 1i, rest in 4 (Recommended)"): AMD's XOP-encoded instructions (prefix 8F), which
  clang takes and no stage had covered — TBM's general-purpose ones in 1i beside BMI, XOP's vector instructions
  and FMA4 in stage 4 beside AVX / FMA.
- Symbols in shift counts and bit offsets (user, 2026-11-16: "Accept everywhere (Recommended)"): the counts of ror /
  rol / rcl / rcr / shl / sal / shr / sar / shld / shrd and the offsets of bt / bts / btr / btc take `offset x`, as
  clang (R_X86_64_8; Mach-O UNSIGNED of 1 byte), as rorx's count and TBM bextr's control do; in the 1i commit.
  Lifts plan-tls.md 3d2's last deliberate reject of a symbol in an immediate (the INT / RET one went in 1g2).
- `xacquire` / `xrelease` (user, 2026-11-16: "As GNU as (Recommended)"): with an instruction on the line, they need
  a lock-prefixed lockable instruction (not cmpxchg16b, as GNU as) or an xchg, and `xrelease` alone also a mov to
  memory (not the moffs form, A2 / A3, which the SDM leaves out), else an error, as GNU as ("missing `lock' with
  `xacquire'", "invalid instruction `movbe' after `xacquire'"); clang emits F2 / F3 before anything, which can turn
  the instruction into another (`xacquire movbe` is crc32, `xrelease bsf` tzcnt).  In the 1i commit.  The
  question said GNU as takes only an xchg with memory; it goes by encoding (86 / 87 taken, registers too; the
  accumulator form 90+r rejected).  Asked again (user, 2026-11-16: "Memory only (Recommended)"): an xchg with a
  memory operand, the SDM's pairing.
- A lock, repeat prefix or lock-elision hint with prefixes alone after it on its line (`lock fs`, `rep fs`,
  `xacquire lock`, `xacquire fs`) is an error (user, 2026-11-16: "Reject, as GNU as (Recommended)"); clang emits the
  bytes, and 1e took `lock fs` as F0 64.  Prefixes between a hint and its instruction stay (`xacquire fs lock add
  ...`, as GNU as).  In the 1i commit.
- `push fs` / `pop fs` / gs (user, 2026-11-17: "As GNU as (Recommended)"): `push fs` and `pushq fs` are the 64-bit
  0F A0, `pushw fs` 66 0F A0, as GNU as; clang emits 66 0F A0 for `push fs` and has no spelling for the 64-bit push.
- GNU-only spellings in 1j (user, 2026-11-17: "ud0 only (Recommended)"): `ud0 r, r/m` (0F FF /r) at 16 / 32 / 64
  bits, as `int1` (clang has none); the explicit-operand `monitor rax, ecx, edx` / `mwait eax, ecx` / monitorx /
  mwaitx stay errors, as clang (the bare forms say the same), like `crc32b`.
- 1j in two commits, as 1g: 1j1 the classic system instructions (control / debug / segment register moves,
  push / pop fs / gs, msr / pmc / tsc / cpuid, the fences, prefetches, cli / sti / clac / stac, in / out, the
  descriptor-table, LDT, task and MSW instructions, lar / lsl / verr / verw, clts, sysret / sysenter / sysexit
  (into asm/x64/ctrl), swapgs, invlpg / invd / wbinvd / wbnoinvd / invpcid / invlpga, monitor / mwait (x),
  xgetbv / xsetbv, rdrand / rdseed, the fs / gs bases, rdpid, rdpkru / wrpkru, the xsave and fxsave families,
  ldmxcsr / stmxcsr, the cache-line instructions, clzero, cldemote, rsm, ud0 / ud1); 1j2 the extensions (VMX,
  SVM, TSX, CET, SGX, WAITPKG, movdiri / movdir64b, enqcmd, serialize, uintr and the rest clang takes).
- The MSR-immediate forms (`rdmsr r64, imm32`, `wrmsrns imm32, r64`, `urdmsr`, `uwrmsr`; user, 2026-11-17: "Both
  spellings (Recommended)"): the imm32 takes -2^31..2^32-1, so `rdmsr rax, 0xC0000080` (EFER) works as GNU as's
  urdmsr does; clang checks it as signed and wants `-0x3fffff80`.
- `rstorssp` / `clrssbsy` memory (user, 2026-11-17: "qword, as GNU as (Recommended)"): `qword ptr` or unsized, the
  SDM's m64, as GNU as; clang takes `dword ptr` and rejects `qword ptr`.
- x87 (stage 2; user, 2026-11-20): swapped operands on the non-commutative popping forms (`fsubp st, st(1)`,
  fsubrp / fdivp / fdivrp) are an error, as GNU as ("Reject, as GNU as (Recommended)"; clang encodes them as
  `fsubp st(1), st`, the other operation than written); faddp / fmulp take either order, as both.  The 8087 / 287
  relics fdisi / feni / fsetpm and their fn forms are rejected, as clang ("Reject, as clang (Recommended)").  A bare
  fadd / fsub / fmul / fdiv is faddp / fsubp / fmulp / fdivp st(1), st, as clang ("Take them, as clang
  (Recommended)"; GNU as rejects them).
- Stage 3 (user, 2026-11-21): asm/x64/sse grows as an instruction table — one row per encoding form (mnemonic,
  prefix, map, opcode, operand classes, imm) and one encoder matching the operands against a mnemonic's rows, the
  parser looking a mnemonic up; XMM0..15 and new MMX registers MM0..7 as operands; native's int API stays as it is
  ("Instruction table (Recommended)").  Landed in four commits ("Four commits (Recommended)"): 3a XMM operands and
  the SSE / SSE2 floating point (arithmetic, compares, conversions, moves, shuffles, the .s forms); 3b SSE2 packed
  integer and MMX; 3c SSE3, SSSE3, SSE4.1, SSE4.2; 3d AES, CLMUL, SHA, GFNI's SSE forms, Key Locker's XMM forms,
  SSE4a and 3DNow! with emms / femms.  (GFNI, SSE4a and 3DNow! were found by the mnemonic sweep: 310 names clang
  takes with XMM or MMX operands.)
- Prefixes before SSE / MMX and rex64 (user, 2026-11-22): `data16` before an instruction of the SSE table (XMM or
  MMX operands) is an error, as GNU as ("data size prefix invalid"; clang emits the 66, which makes addps addpd
  and an MMX instruction its XMM one) — in 3b ("Reject, as GNU as (Recommended)").  `rex64` follows GNU as: its
  REX.W goes after the legacy and mandatory prefixes, merged into the instruction's own REX (`rex64 mov r9d, eax`
  49 89 c1, `rex64 movd xmm0, eax` 66 48 0f 6e c0), an error where the instruction has REX.W already ("same type
  of prefix used twice"); clang emits 48 where it is written, ignored before another REX or a mandatory prefix — a
  commit of its own after 3b ("As GNU as, own commit (Recommended)").  `emms` moves from 3d into 3b, with the MMX
  set ("Into 3b (Recommended)"); femms stays with 3DNow! in 3d.
- data16 before an operand-size immediate (user, 2026-11-22: "Reject, add pushw imm (Recommended)"): an error
  where data16 narrows an instruction's immediate (MOV's B8+r and C7, the ALU group's 05 / 81, test's A9 / F7,
  imul's 69, push's 68 with an imm32), as for rex64 — bnas, clang and GNU as all emit the imm32, which the CPU
  reads as an imm16 and then the rest as another instruction (GNU as alone narrows push's).  The 16-bit forms are
  written with a 16-bit operand (`mov ax, 1`); for push, GNU as's `pushw imm` / `push word ptr imm` (66 68 iw) is
  added, which bnas lacked (clang drops the size there: `push word ptr 0x1234` 68 imm32).
- data16 before a relative branch (user, 2026-11-23: "Reject both (Recommended)"): an error before xbegin and
  before a relative jmp / jcc / call / loop-family branch without REX.W.  bnas and clang emit the 66 and a rel32:
  Intel's SDM makes 66 C7 F8 cw XBEGIN rel16, so every CPU reads a rel16 and 2 stray bytes; on a near branch Intel
  ignores the 66 in 64-bit mode and AMD honors it (a rel16 and a 16-bit target), so the length depends on the CPU
  (GNU as narrows call to rel16, broken on Intel the other way).  With REX.W the 66 has no effect: `data16 data16
  rex64 call __tls_get_addr@PLT` stands.
- Far indirect jmp / call (user, 2026-11-14: "By operand size (Recommended)"): FF /5 / FF /3 encoded as the
  operand's size defines — `dword ptr` 66 FF (m16:16, as GNU), `fword ptr` FF (m16:32, as both), `tbyte ptr`
  REX.W FF (m16:64); `ljmp` / `lcall` need a size.  Departs from clang, which drops the 66 / REX.W those
  sizes call for (and gives `ljmp [rax]` REX.W but `lcall [rax]` none).
- Stage 4 (user, 2026-11-23): in five commits ("Five commits (Recommended)"): 4a the VEX table (asm/x64/avx), YMM
  registers and `ymmword ptr`, AVX's floating point (the VEX forms of SSE .. SSE4.1's, 128- and 256-bit; vcmp with
  its 32 predicate names; vbroadcastss / sd / f128, vinsertf128, vextractf128, vperm2f128, vpermilps / pd,
  vmaskmovps / pd, vtestps / pd, vzeroupper, vzeroall, vldmxcsr, vstmxcsr; the .s forms) and {vex} / {vex2} /
  {vex3}; 4b AVX / AVX2 integer (the VEX forms of SSE2 .. SSE4.2's, AVX2's broadcasts, permutes, variable shifts,
  masked moves, vpblendd, vinserti128 / vextracti128); 4c VSIB memory operands (an XMM / YMM index, which stage 5
  reuses) and the eight gathers; 4d FMA3, F16C, the VEX crypto forms (VAES, VPCLMULQDQ with its names, GFNI,
  SHA512, SM3, SM4) and AVX-VNNI / IFMA / NE-CONVERT / VNNI-INT8 / INT16; 4e AMD's FMA4 and XOP vector
  instructions (vpcom's predicate names).  Scope from the mnemonic sweep (every LLVM v-name with XMM / YMM
  operands, 242,511 lines): 473 names clang encodes VEX or XOP (7 of them, AVX-VNNI / IFMA and vcvtneps2bf16, only
  after {vex}); the 406 EVEX-only names are stage 5's.  Encoding as clang: C5 where it holds the fields, a
  commutative instruction's two sources swapped to reach it (`vaddps xmm0, xmm1, xmm8` is c5 b8 58 c1; GNU as
  gives c4 c1 70 58 c0), a move between registers in its store form where that reaches it (both).  The text-table
  helpers sse's encoder uses (finding a mnemonic's lines, tokens, hex) move into a shared leaf package that sse,
  avx and later avx512 import ("Shared leaf package (Recommended)").  A gather whose mask, index and destination
  registers are not all different is an error ("Reject (Recommended)"; #UD at run time; clang and GNU as warn), as
  the string-operand decision of 2026-11-14.
- Stage 5 (user, 2026-11-25): in six commits ("Six commits (Recommended)"): 5a the EVEX infrastructure (the prefix
  encoder, xmm16..31 / ymm16..31 / zmm0..31 and k0..k7, the decorations {k} {z} {1toN} {rn-sae} .. {sae}, the
  compressed disp8*N, the VEX-or-EVEX choice as clang's: VEX where it fits, else EVEX or after {evex}), the 51
  mask instructions (kand .. kxor), and the EVEX forms of AVX's floating point; 5b AVX-512F / VL / DQ's floating
  point new to EVEX (vblendm, vcompress / vexpand, vfixupimm, vgetexp / vgetmant, vrndscale, vscalef, vrcp14 /
  vrsqrt14, the unsigned converts, vfpclass, vrange / vreduce, vcmp into a mask) and FMA's EVEX forms; 5c integer
  (AVX / AVX2's EVEX forms, BW / DQ / CD / VBMI / VBMI2 / BITALG / VPOPCNTDQ / IFMA / VNNI / VP2INTERSECT: vpcmp
  with its predicates, vptestm, the down-converting vpmov, vpternlog, vpermi2 / t2, ...); 5d the gathers and
  scatters with ZMM indexes, the EVEX crypto / GFNI forms, the seven names EVEX by default (vpdpbusd .., which
  take {vex} until then), and Xeon Phi's ER / PF / 4FMAPS / 4VNNIW; 5e FP16 (maps 5 and 6); 5f AVX10.2 and BF16.
  The EVEX rows extend asm/x64/avx's table and engine ("Extend asm/x64/avx (Recommended)"), the prefix encoder a
  package asm/x64/evex beside asm/x64/vex, replacing the stage list's asm/x64/avx512.  Scope from clang's sweep
  (every v-name and k-name with ZMM / XMM16+ / mask operands): about 830 names — 294 EVEX forms of the VEX
  table's, 247 other AVX-512, 131 FP16, 65 AVX10.2 / BF16, 32 Xeon Phi, 8 gathers / scatters, 51 mask
  instructions.
- Stage 7, the 32-bit address size (user, 2026-12-02): three commits — 7a 32-bit memory operands everywhere (the 67
  prefix in clang's order: segment, 67, 66, lock; a string instruction's rep, 67, segment), `addr32`, the relocations,
  the string instructions, xlat and loop; 7b the 32-bit explicit forms of the implicit-address instructions; 7c riz /
  eiz.  Both tools agree, so not asked: a 32-bit address's displacement is any 32-bit value (`[eax + 0xffffffff]` is
  `[eax - 1]`); `xlat byte ptr [ebx]` is 67 D7, as GNU as, by 1j's xlat rule (clang drops the 67); `addr32 mov al,
  [0x1000]` the ModR/M form, as clang (GNU as the moffs form).
- Relocations of a 32-bit address (user, 2026-12-02: "GNU as's (Recommended)"): a symbol in its displacement is
  R_X86_64_32 (Mach-O's unsigned 4-byte form), as GNU as — the address wraps mod 2^32, so a symbol at 2 .. 4 GiB is
  a valid target clang's R_X86_64_32S cannot link; a TLS offset there (`[ebx + x@tpoff]`) is an error, as GNU as
  (clang writes TPOFF32).
- `addr32` (user, 2026-12-02: "Raw, reject meaning changes (Recommended)"): a raw 67 where it is written, as clang and
  as bnas keeps data16 — two where the operand has its own (`addr32 mov eax, [ebx]` 67 67 8B 03); an error where it
  would change the address or the length: before a memory operand of 64-bit registers or a RIP-relative one (clang's
  `addr32 mov eax, [rbx]` addresses [ebx]) and before a 64-bit moffs form.
- Implicit-address instructions' 32-bit forms (user, 2026-12-02: "Take all, CPU has them (Recommended)"): each
  instruction whose 64-bit explicit form bnas takes gets its 32-bit one, 67-prefixed — clzero eax, invlpga eax, ecx,
  vmload / vmsave / vmrun eax, psmash eax (GNU as's; clang wrongly says "requires: Not 64-bit mode") and invlpgb eax,
  edx (clang's two-operand spelling, which neither tool takes in 32 bits); umonitor eax, movdir64b / enqcmd / enqcmds
  eax, [ebx] as both.  pvalidate / rmpadjust and monitor / mwait keep no explicit forms (1j's decision); `addr32`
  before the bare mnemonic writes them.  Corrected 2026-12-03 by 7b's review: the question said psmash keeps no
  explicit form, but bnas, clang and GNU as all take `psmash rax`, so the rule chosen takes `psmash eax` (as GNU as);
  and GNU as does take a 32-bit INVLPGB, spelled with three operands (`invlpgb eax, ecx, edx`, 67 0F 01 FE; clang has
  no such spelling) — left out (user, 2026-12-07: "Leave it out (Recommended)"), as 1j's monitor / mwait
  forms; `addr32 invlpgb` writes 67 0F 01 FE.
- riz / eiz (user, 2026-12-02: "Yes, as clang, own commit (Recommended)"): 7c, as clang — `[rax + riz]` a SIB with
  no index (8B 04 20), a scale with it kept (`[eax + eiz*4]` 67 8B 04 A0), `[riz]` / `[eiz]` errors; through
  x64.Operand.Sib with a scale for the empty index.  GNU as encodes `[rax + riz]` with no SIB and rejects the scaled
  form.

## Progress

- 1a1 — landed binate `acdc70212` (2026-11-11): adc / sbb, the accumulator's short forms of the ALU group and
  TEST (in the shared encoder, so the native backend emits them too), xchg, the flag instructions (clc / stc /
  cmc / cld / std / lahf / sahf, pushf / popf), cbw / cwde / cdqe / cwd; the no-operand instructions in one
  table.  Push of an immediate was already there.

- 1a2 — landed binate `03e21a13c` (2026-11-11): the moffs forms of mov and movabs (A0-A3: `mov` with AL / AX /
  EAX / RAX and an address past a sign-extended 32 bits, `movabs` with any absolute memory operand); a 64-bit
  address elsewhere, or a MOV of one clang reads as a symbol (a label-difference constant's, a symbol's), is an
  error, where clang keeps its low 32 bits.  Also: a rejected x86-64 instruction leaves nothing in its section.

- 1b — landed binate `9cc1c0794` (2026-11-11): rol / ror / rcl / rcr, shld / shrd, mul and the one-operand imul,
  `imul r, imm` (as `imul r, r, imm`); a shift's count optional (1, or cl for shld / shrd), sal as shl.  Against
  clang, beside the deliberate rejects: `rol al, x` and `rol ax, cx` are APX new-data-destination forms to clang
  (stage 6).

- 1c — landed binate `19982a2a4` (2026-11-12): bt / bts / btr / btc (register or imm8 offset), bsf / bsr,
  lzcnt / tzcnt / popcnt (segment, 66, F3, REX), bswap of a 32- or 64-bit register.

- 1d — landed binate `78be67139` (2026-11-12): cmov<cc>; set<cc> (byte register or memory, clang's byte
  suffix `setneb`), movzx / movsx / movsxd in the parser (an unsized source a byte beside a 16-bit
  register, otherwise ambiguous; movsxd's a dword); the pe / po condition spellings.  Found: 1k.

- 1e — landed binate `a30d6e453` (2026-11-13): xadd, cmpxchg, cmpxchg8b / cmpxchg16b (`xmmword ptr`, SZ128);
  lock / xacquire / xrelease as prefixes written as instructions; the F0 after any 0x66, clang's order
  (x64.LockNext: `lock xadd word ptr [rbx], ax` is 66 F0 0F C1 03).  The lock check as decided above, xchg's
  memory either operand (GNU as takes `lock xchg rax, [rbx]`); another prefix between a lock and its
  instruction an error (clang's: `lock fs add ...`), one prefix alone after it that prefix's byte (`lock fs` is
  F0 64, clang's).  `lock lock add ...` / `lock lock` are rejected, as GNU as (clang: one F0) — user
  2026-11-13: "I think rejecting lock lock (etc.) is fine."  An instruction byte while LockNext's flag is set
  is an assembler error,
  so a misplaced LockNext fails rather than lock a later instruction.

- 1f — landed binate `e317cbc64` (2026-11-14): the string instructions movs / cmps / scas / lods / stos / ins /
  outs (by suffix, or with their operands written out) and rep / repe / repz / repne / repnz, in the new
  sub-package asm/x64/strop (x64.Rep_stosb / Rep_stosq, unused, folded into it); the prefixes written as
  instructions moved to parse/x64_prefix.bn.  The rep and string-operand decisions above; a rep before bsf /
  bsr comes after the operand's segment override, as clang's.  Two calls named in the landing request the
  user answered "yes": two lock-elision hints are an error (as two repeat prefixes), and a lock beside a
  repeat prefix is an error (no instruction takes both; clang keeps one byte of `rep lock` alone).

- 1g1 — landed binate `7cf998926` (2026-11-14): the control instructions in the new sub-package asm/x64/ctrl —
  enter, leave, loop / loope / loopne / jrcxz / jecxz (a rel8: the new fixup x64.FIX_REL8, ELF R_X86_64_PC8 with
  addend - 1, Mach-O a 1-byte BRANCH), retf / retfq, iret / iretd / iretq (`iret` 66 CF, as clang), hlt, pause,
  int1 (GNU's; clang takes none); far indirect jmp / call / ljmp / lcall by operand size (the decision above;
  fword / tbyte are x64.SZ48 / SZ80).  enter / retf immediates past their fields are errors (clang truncates).
  A review found ld64 drops a 1-byte BRANCH's addend (clang's own objects mislink, MAJOR); as the user decided, a
  Mach-O rel8 that would carry one is patched in place without .subsections_via_symbols, else an error
  (claude-todo-done.md).

- 1g2 — landed binate `8b1b4f48c` (2026-11-14): `[rip + x@GOTPCREL]` a memory operand to every encoder, its fixup
  as clang marks it (the 64-bit MOV load FIX_GOTPCREL; a 32- / 64-bit register loaded or operated on from a slot,
  CALL / JMP relaxable, FIX_REX_GOTPCRELX / FIX_GOTPCRELX; any other FIX_GOTPCREL_PLAIN; Mach-O X86_64_RELOC_GOT),
  but LEA plain (a review found clang's relaxable 64-bit LEA rewritten into `or reg, imm32` by GNU ld / lld, MAJOR;
  user: "Plain, as GNU as"); GOT addends still errors (decision above), in every encoder too; on Mach-O a GOT
  reference to a temporary past its atom's symbol an error (clang's form misleads ld64).  Symbols in int / ret /
  retf / enter immediates (decision above).  Left in claude-todo.md: bnld takes none of the new GOT relocations;
  an absolute symbol before `@GOTPCREL`.

- 1i — landed binate `131a40a4e` (2026-11-16): asm/x64/vex (the VEX prefix, C5 where it holds the fields, else
  C4, as clang; AMD's XOP prefix 8F) and asm/x64/gpext (BMI1 / BMI2, TBM with bextr's imm32, ADX, MOVBE, CRC32),
  their parser (parse/x64_gpext.bn) and x64.EmitRexRM.  With it, the decisions above: symbols in shift counts and
  bit offsets; xacquire / xrelease as GNU as but an xchg memory-only and no moffs mov; prefixes alone after lock /
  rep / a hint an error (1e's `lock fs` had been F0 64).  APX's EVEX forms clang picks (movbe between registers,
  adcx / adox with three operands) are stage 6's.  Left in claude-todo.md (the x86-64 coverage entry): `[rip]` /
  `[rip ± n]` with no symbol; `@PLT` / `@GOT` in a memory operand.

- x64.bni split — landed binate `0d7e38b30` (2026-11-17; user: "can you split x64.bni as a preliminary step?",
  then "Four moves (Recommended)"): x87 into asm/x64/x87 (stage 2 extends it), the prefixes written as instructions
  into asm/x64/prefix (LockNext stays in x64), int / int3 / ud2 / syscall into asm/x64/ctrl, the flag instructions
  into asm/x64/flags; x64.bni 964 -> 861 lines.

- 1j1 — landed binate `be81b6436` (2026-11-17): asm/x64/sys (the system instructions listed in the 1j decision
  above) and its parser (parse/x64_sys.bn, x64_sysreg.bn), sysret / sysenter / sysexit in asm/x64/ctrl; plus, as
  clang takes them and no stage had listed them, lfs / lgs / lss (sys) and xlat (asm/x64/strop).  The parser also
  reads what clang reads as registers: db0..db15 (lower case only, DR0..DR15; they had been symbols, so `mov db7,
  rax` stored to memory), flags / eflags / rflags, mxcsr, ssp, fpsr, fpcr, dirflag, tmmcfg, fp0..7 (errors, as
  clang); and the size names mmword (qword) and xword (tbyte).  Proposed when asking to land, and landed on the
  user's "wait 4 minutes, then go ahead" (neither answered directly): xlat's operand under the 1f string-operand
  rule (exactly [rbx], any segment emitted: `xlat byte ptr fs:[rbx]` is 64 D7, as GNU as; clang drops the
  override and ignores the address); `ymmword` / `zmmword ptr` on the any-size instructions (lgdt, xsave, ..)
  come with stage 4 / 5's size keywords (adding them changes what lea / setcc take too).

- 1j2 — landed binate `387ee9af8` (2026-11-18; user: "go ahead", then "wait 3 minutes, then land"): asm/x64/virt
  (VMX, SMX's getsec, SVM, SGX, TDX, SEV-SNP); in asm/x64/sys TSX (xbegin's abort target a new fixup kind,
  x64.FIX_REL32_PC: R_X86_64_PC32 / X86_64_RELOC_BRANCH, as clang writes it), CET, WAITPKG, movdiri / movdir64b /
  enqcmd(s), serialize, hreset, UINTR, ptwrite, lkgs, pconfig, rdpru, invlpgb, tlbsync, pbndkb, erets / eretu,
  wrmsrns, the MSR lists and the immediate-MSR forms (VEX map 7), prefetchrst2, Key Locker's forms without XMM
  operands, VIA PadLock and AMD's LWP; in asm/x64/gpext movrs, the remote atomics and cmp<cc>xadd.  A sweep of
  LLVM's mnemonic table (each name bnas did not know, tried in llvm-mc with general-register, memory and immediate
  operands) found getsec, Key Locker, PadLock, MOVRS and LWP after the first review, and the general-purpose gaps
  now under 1k.  Kept differences: the decisions above; GNU as's rejections of prefixes clang emits (lock / rep /
  the hints, repne before PadLock's own F3) and of xabort past an imm8; aes*wide*kl memory of any size (clang; GNU
  as only size 0).  Not yet taken: 32-bit addresses (umonitor r32, movdir64b / enqcmd r32: stage 7), movdir64b's
  `zmmword ptr` (stage 5's size), Key Locker's XMM forms (stage 3).  `xbegin sym@PLT` on Mach-O is a BRANCH, as
  `call sym@PLT` is (the open `@PLT` entry in claude-todo.md).

- 1k1 — landed binate `f862e3ded` (2026-11-18; user: "yes (and yes)"): ah, ch, dh and bh, as x64.AH..BH, register
  numbers of their own (20..23, encoded as 4..7 with no REX); an instruction with a REX beside one is an error, as
  clang's.  Register operands are now checked in every core encoder (regOk: RAX..R15, or AH..BH at 8 bits, before
  any byte) and every REX's numbers in emitRexF — an out-of-range number used to encode silently as another
  register; JmpReg / CallReg and sse's GP <-> XMM encoders (bare numbers) check theirs.  `rex64` before an
  instruction naming ah..dh is an error, as GNU as (clang emits it, making them spl..dil), following the prefix
  decisions above (named in the question to land, which the user answered "yes").

- 1k2 — landed binate `294093c33` (2026-11-18; user: "yes"): clr, inb / inw / inl / outb / outw / outl (the port
  alone), mov.s (x64.MovS), movnti (gpext); the pseudo-prefixes {disp8} / {disp32} (asm.Assembler.X64Disp, for
  each ModR/M memory operand with a base; x64.Operand.Disp8 the per-operand form) and {rex} (asm.Assembler.X64Rex,
  in the assembler's instruction-byte emitters: 40 before the first byte that is no legacy prefix, an instruction's
  own REX standing for it, first before prefixes alone; an error beside ah..dh and before VEX / XOP; a GOT operand
  after it takes R_X86_64_REX_GOTPCRELX), after a statement's labels or after a prefix but lock / rep.  Kept
  differences: {rex}'s 40 goes after legacy prefixes and merges into a REX of the instruction's own, as GNU as
  (clang writes REX bytes the processor ignores: `{rex} fs mov` 40 64, `rex64 {rex} mov` 48 40); {disp16} and
  GNU as's {load} / {store} are rejected, as clang (user, 2026-11-18: "Reject, as clang (Recommended)"); on Mach-O `mov eax,
  [rbx + x]` (a sign-extended disp32 against a symbol) is rejected — clang takes that one form as
  X86_64_RELOC_UNSIGNED, zero-extended, and rejects `add eax, [rbx + x]` and the indexed forms with "32-bit
  absolute addressing is not supported in 64-bit mode", as bnas does them all.

- Stage 2 (x87) — landed binate `7ac5508c0` (2026-11-20; user: "yes, go ahead; then continue"): every x87
  instruction clang takes in 64-bit mode in asm/x64/x87 (the stack registers St(i), ST0..ST7 numbered 64..71; the
  loads and stores; the arithmetic with Intel's crossed DC / DE sub / subr and div / divr; the comparisons; the
  stack, fcmov, the transcendental and constant instructions; the control word, environment, state and status
  word, the waiting forms FWAIT first) and its parser (parse/x64_x87.bn: `st` / `st(i)` with clang's index errors,
  the operands clang implies where none are written, a memory size choosing the form).  Kept differences: the x87
  decisions above; lock / rep before them (GNU as).  Found by its review and fixed before landing: a waiting
  form's segment override went on the FWAIT (`fstcw word ptr fs:[rax]` 64 9B ..; now 9B 64 .., as clang and GNU
  as).  General parser gaps the review found are in claude-todo.md (the x86-64 parser coverage entry: float /
  double / long ptr, ptr required, `offset st`).

- Stage 3a (SSE / SSE2 floating point) — landed binate `e5d6acde4` (2026-11-21; user: "wait 4 minutes, then go
  ahead"): asm/x64/sse's instruction table (sse_table.bn: lines "<mnemonic> <prefix> <map> <opcode> <operand
  classes>" in a string, in parts by family; sse_emit.bn's Has / Emit match a mnemonic's lines against x64
  operands and encode the first that fits, allocating nothing) with SSE / SSE2's floating point, 102 forms, and
  the cmp<pred>ps .. sd names with clang's second spellings (eq_oq .. ord_q); the parser reads xmm0..xmm15
  (parse/x64_sse.bn), and movsd / cmpsd are SSE's with an XMM register on the line, else the string instructions.
  Kept differences: an XMM register in a memory operand is an error, as GNU as (clang encodes the general register
  of its number: [rbx + xmm9*4] as [rbx + r9*4]); lock / rep / xacquire / xrelease before an SSE instruction are
  errors, as GNU as (clang reads rep addps as addss).  Found by its review and fixed before landing: rep before
  SSE movsd / cmpsd was taken; clang's eq_oq .. ord_q spellings were missing; an error named a predicate name's
  base (cmpsd for cmpltsd).  The MMX-operand conversions (cvtpi2ps, cvtps2pi, cvttps2pi, cvtpi2pd, cvtpd2pi,
  cvttpd2pi) go with 3b, which adds the MMX registers.

- Stage 3b (SSE2 packed integer and MMX) — landed binate `065bb57a8` (2026-11-22; user: "wait 4 minutes, then go
  ahead"): the table's second part (sse_table_int.bn, 173 forms): SSE2's packed-integer instructions with XMM and
  MMX operands, the shifts by an immediate (an opcode extension in ModR/M's reg field, written 71/6), pshufd / hw
  / lw / pshufw, pextrw (and its SSE4.1 store), pinsrw, pmovmskb, movd / movq / movdqa / movdqu with stores and
  `.s` forms, movntdq / movntq, maskmovdqu / maskmovq, movq2dq / movdq2q, the MMX conversions; emms (0F 77, moved
  from 3d); the operand classes in sse_class.bn with MMX ones (P, N, Q) and general-register ones (D, Y, J);
  mm0..mm7 (80..87) in the parser, no base or index.  data16 before an instruction of the table is an error (the
  decision above).  Found by its review and fixed before landing: emms missing; data16 taken; the table-shape
  test's gaps (r/m once, the immediate last, its checks never seen to fire).  Clang agrees on a 52,190-line sweep
  of the 85 names and 17 operand kinds, every [rip + x] / symbol form (ELF, Mach-O), and an MMX-register sweep of
  every LLVM mnemonic (but the SSSE3 MMX forms and 3DNow!, 3c / 3d).

- rex64 — landed binate `668d26212` (2026-11-22; user: "go ahead and land"): rex64 before an instruction is its
  REX.W, after the legacy and mandatory prefixes and merged into the instruction's own REX, as GNU as places it
  (asm.Assembler.X64RexW in the instruction-byte emitters; `rex64 mov r9d, eax` 49 89 c1, `rex64 movd xmm0, eax`
  66 48 0f 6e c0, `rex64 lock add` f0 48, `rex64 fstcw` 9b 48 d9 38); alone, or before prefixes alone, its 48.
  Errors, as GNU as: a REX.W of the instruction's own, two rex64 before an instruction, VEX / XOP after it; and
  (the decision above) an immediate REX.W widens (X64RexWide: MOV's B8+r one, a 16-bit one).  rex64 before ah..dh
  stays an error everywhere: GNU as rejects it beside a register or memory operand but encodes `rex64 mov dh, 5`
  as 48 b6 05, which is mov sil, 5 (so "as GNU as" in 1k1 above holds for those forms only).  Its review found two
  older MAJOR bugs, in claude-todo.md: a prefix written before an x87 waiting form goes before its FWAIT (stage
  2), and data16 before an operand-size immediate (all three tools: an imm32 the CPU reads as an imm16).

- x87 waiting forms after a prefix written as an instruction — landed binate `26a2fec4a` (2026-11-23; user:
  "actually, go ahead and land now"): the form's FWAIT goes before the prefixes (`fs fstcw word ptr [rax]` 9b 64
  d9 38, `data16 fstenv [rax]` 9b 66 d9 30), as GNU as; clang emits the prefix first, which makes it the FWAIT's.
  After the 9B the prefixes keep the order written (GNU as puts a segment's before 66).

- data16 — landed binate `dda6e4f85` (2026-11-23; user: "wait 4 minutes, then land"): data16 before an imm32 it
  narrows (MOV B8+r / C7, ALU 05 / 81, TEST A9 / F7, IMUL 69, push's 68) or before a relative branch without REX.W
  (xbegin, jmp, jcc, call, the loop family) is an error, as decided above (asm.Assembler.X64Data16;
  x64.Data16BranchOk); REX.W, a 64-bit register's or rex64's, overrides the 66.  GNU as's `pushw imm` / `push word
  ptr imm` give the 16-bit push of an immediate (66 6A ib / 66 68 iw; `push word ptr 2*3` the shorter 66 6a 06
  where GNU as has 66 68 06 00, and `pushw 0x10000` an error where GNU as truncates).  data16 alone on its line
  before an instruction on the next stays its 66, as in GNU as.

- Stage 3c (SSE3, SSSE3, SSE4.1, SSE4.2) — landed binate `c990ba4c1` (2026-11-23; user: "wait 4 minutes, then
  land"): the table's third part (sse_table_sse4.bn, 98 forms): SSE3's addsub / hadd / hsub, lddqu and the
  duplicating moves; SSSE3's with XMM and MMX operands; SSE4.1's blends (the variable ones with or without their
  xmm0 written), round, dot products, extracts and inserts, pmovsx / pmovzx, ptest, movntdqa and the integer
  operations it adds; SSE4.2's string compares and pcmpgtq.  Operand classes K (pextrd / pinsrd), L (pextrq /
  pinsrq, REX.W) and Z (the blends' xmm0, encoded nowhere).  Clang agrees on a 55,172-line sweep of the 79 names,
  on every [rip + x] / symbol form (ELF, Mach-O), and the MMX-register sweep of every LLVM mnemonic now differs
  only by 3DNow!.  Its review found no wrong encoding (test gaps fixed: the shape check of Z's place and of K32 /
  L64); two older parser gaps it noticed (notrack, a three-operand unknown mnemonic's message) are in
  claude-todo.md.

- Stage 3d (AES, CLMUL, SHA, GFNI, Key Locker, SSE4a, 3DNow!) — landed binate `66e9bd6ed` (2026-11-23; user: "wait
  4 minutes, then land"): the table's fourth part (sse_table_ext.bn, 53 forms) and femms; CLMUL's selector names
  as aliases (sse_alias.bn, beside the compare predicates'); the encoder reworked around an operand list and a
  row: 3DNow!'s opcode after the operand (written 0f.9e), two immediates and a fourth operand (Emit4, for SSE4a's
  insertq), a class A of memory of any size (Key Locker's handle, as clang).  Kept difference: a 3DNow! [rip + x]
  counts the opcode byte after its rel32, as GNU as (R_X86_64_PC32 x-5; Mach-O SIGNED_1); clang leaves it out, so
  its rel32 addresses the byte after the target.  The MMX-register sweep of every LLVM mnemonic now agrees with
  clang in full.  Stage 3 is complete.

- Stage 4a (AVX floating point) — landed binate `d90ce5474` (asm/x64/optab: the tables' text reading and the
  general operand classes, moved out of sse) and `03d7ef475` (2026-11-23; user: "yes"): asm/x64/avx, a VEX table
  of 262 forms (the VEX forms of SSE .. SSE4.1's floating point at 128 and 256 bits; vbroadcastss / sd / f128,
  vinsertf128, vextractf128, vperm2f128, vpermilps / pd, vmaskmovps / pd, vtestps / pd, vzeroupper, vzeroall,
  vldmxcsr, vstmxcsr, the .s forms), vcmp's 46 predicate names, ymm0..15 (avx.YMM0 = 96) and `ymmword ptr`
  (x64.SZ256), {vex} / {vex2} / {vex3} (asm.Assembler.X64Vex3, X64VexDone).  The table was built from clang: a
  sweep of every name over every operand shape, decoded back into rows.  As clang: the first form that fits,
  unless a later one reaches C5 where it does not (a commutative instruction's sources swapped, a move's store
  form); {vex*} needs a VEX instruction right after it, so before an XOP one or a prefix written as an instruction
  it is an error (GNU as takes both).  Kept differences: a vcmpps / pd predicate written as a symbol is never
  swapped (clang swaps it, computing another comparison if the symbol is an asymmetric predicate); data16 / lock /
  rep / xacquire before a VEX instruction are errors (GNU as); a YMM register is no base or index.  Seen for stage
  5: clang reads a fourth immediate of vaddss .. vcvtsd2ss as an embedded rounding mode (EVEX), and memory of no
  size after a YMM destination of vcvtpd2ps / vcvtpd2dq / vcvttpd2dq as 512 bits (EVEX).

- Stage 4b (AVX / AVX2 integer) — landed binate `526f9b0ce` (2026-11-24; user: "wait 4 minutes, then land"): 367
  integer forms in three parts (avx_table_int.bn arithmetic, avx_table_int_logic.bn logic / compares / shifts /
  packs / shuffles / blends, avx_table_int_move.bn moves / inserts / extracts / extensions / AVX2's broadcasts,
  lane and cross-lane permutes, masked moves), the VEX forms of SSE2 .. SSE4.2 at 128 bits and AVX2's at 256.  The
  swaps clang makes to reach C5 now come from a probe of every map-0F register form (avx/rows.py reads it), not a
  list: the commutative 0F integer instructions, and vmovdqa / vmovdqu / vmovq's store forms.
  x64_avx_choice_test.bn pins that choice for every map-0F register form of 4a and 4b, and the general registers
  of each width each form takes.  Seen for stage 5: clang encodes as EVEX a shift by an immediate of memory,
  vpbroadcastb .. q from a general register, vpermq / vpermpd with three operands, and vmovd between XMM
  registers.

- Stage 4c (VSIB and the gathers) — landed binate `67fafae5f` (2026-11-24; user: "wait 4 minutes, then go ahead"):
  x64.Operand.Vsib (a vector index's size; Index its number), x64.MemVsib, x64.IsVsib, x64.EmitModRMVsib; isMem /
  IsMem are false for a VSIB operand and emitModRMImm refuses one, so only a gather takes it; vex.Emit takes its X
  bit.  The parser takes an XMM / YMM index only in the vector table's operands (Parser.X64Vsib).  AVX2's eight
  gathers (avx_table_gather.bn, classes x / y); overlapping destination / index / mask registers, of any widths,
  are an error (user 2026-11-23).  Kept differences, as GNU as: a vector index outside a gather (clang encodes the
  general register of its number) and beside rip (clang reads it as no base) are errors.  Stage 5 reuses Vsib for
  the EVEX gathers and scatters (ZMM index, the 32 registers).

- Stage 4d (FMA, F16C, the VEX extensions) — landed binate `41e42ab08` (2026-11-24; user: "wait 4 minutes, then
  land"): avx_table_fma.bn (FMA3, 96 forms) and avx_table_ext.bn (82: F16C, VAES, VPCLMULQDQ with its selectors'
  names, GFNI, SHA512, SM3, SM4, AVX-NE-CONVERT, AVX-VNNI-INT8 / INT16, AVX-VNNI, AVX-IFMA).
  asm.Assembler.X64Vex3 became X64Vex (0, 2 for {vex} / {vex2}, 3 for {vex3}).  The seven names clang encodes as
  EVEX unless {vex} is written (vpdpbusd .. vpdpwssds, vpmadd52luq / huq, vcvtneps2bf16; a review checked every
  name of the table against clang, and these are all) take their VEX form after {vex} / {vex2} / {vex3} and are an
  error without one until stage 5 gives them the EVEX form clang emits.  Kept differences, as GNU as, found by the
  review: clang rejects a mnemonic not in lower case after any pseudo-prefix (`{vex} VPDPBUSD`, `{rex} MOV`; plain
  `VPDPBUSD` it takes), bnas takes it; clang keeps {rex} and {vex*} in one slot, the last winning (`{rex} {vex}
  vaddps` is VEX, `{vex} {rex} mov` takes the REX), bnas rejects both.  Seen for stage 5: a scalar FMA's fourth
  operand clang reads as EVEX's rounding mode.

- Stage 4e (FMA4 and XOP) — landed binate `90faac232` (2026-11-25; user: "go ahead"): avx_table_amd.bn, 147 forms:
  FMA4 (VEX 0F 3A, the fourth register in imm8[7:4]; clang takes W 1 between registers), XOP's vector instructions
  (8F, maps 08 / 09 through vex.EmitXop; W 0 between registers), vpermil2ps / pd (class T, an imm4 beside the
  register, a number 0..15), and vpcom's predicate names (lt le gt ge eq neq false true).  {vex*} before XOP stays
  an error, as clang.  Stage 4 is complete: of the 242,511-line sweep of every LLVM v-mnemonic with XMM / YMM
  operands, every line clang encodes as VEX or XOP agrees; the 1,703 that differ are the EVEX lines, stage 5's
  (among them: a fourth immediate as the rounding mode of vaddss / the scalar FMAs, memory of no size as 512 bits,
  the shifts by an immediate of memory, broadcasts from a general register, the three-operand vpermq / vpermpd,
  vmovd between XMM registers, and the seven names that take {vex} here).

- Stage 5a (EVEX infrastructure, the mask instructions, AVX's floating point as EVEX) — landed binate
  `3118536cc` (2026-11-25; user: "wait 4 minutes, then land"): asm/x64/evex (Emit, the 62 prefix; maps 5 / 6);
  x64.Operand.Mask / Zero / Bcst, OP_ROUND (x64.Round), SZ512, EmitModRMN (disp8*N); asm.Assembler.X64EvexDone;
  avx.Xmm / Ymm (0..31) / Zmm / K with XMM16 = 48, YMM16 = 112, ZMM0 = 128, K0 = 160.  The avx table's EVEX lines
  (e0 / e1 / e2 and a decorations token: k, z, b<bits>) follow a mnemonic's VEX lines in the same part; mask classes
  k / h / u / w, rounding O and SAE N, optab's G32 / G64 / Y32.  VEX where a VEX form fits, else the first EVEX
  form, as clang; {evex} is X64Vex 4 (the last of {vex} .. {evex} counts).  282 EVEX lines (the arithmetic and move
  parts, from clang's encodings via avx/genevex.py, genevexB.py and rowsevex.py) and avx_table_mask.bn (63 forms of
  the 51 k instructions, VEX).  Parser: the registers, `zmmword ptr`, decorations after an operand, rounding
  operands, {evex}.  Kept differences, as GNU as: {z} without a write mask (clang drops it), {z} after a later
  operand (clang ignores it), an immediate as the rounding mode (clang reads `vaddps zmm0, zmm1, zmm2, 1` as
  {rd-sae}), {rn-SAE} (clang takes `sae` in any case after the dash).  {evex} kmov (APX's EVEX form) waits for stage
  6.  Of 19,438 probe lines all but 306 agree with clang (those: the kept differences, `{evex}` before forms not
  here yet, three recorded differences); the 242,511-line v-sweep gained no difference; a review's sweep of every
  table line (44,162) found no bytes that differ.

- Stage 5b (AVX-512F / VL / DQ floating point, FMA's EVEX forms) — landed binate `3d51db4e7` (2026-11-26; user:
  "wait 4 minutes, then land; then continue"): 153 instructions' EVEX lines — avx_table_evex_fp.bn (a new part:
  vblendm, the lane broadcasts / inserts / extracts / shuffles, vcompress / vexpand, the unsigned and 64-bit
  converts, vfixupimm, vfpclass with its scalars, vgetexp / vgetmant, vpermi2 / t2 ps / pd, vrange / vreduce /
  vrndscale, vrcp14 / vrsqrt14, vscalef), FMA's 60 (after their VEX lines), vcvtph2ps / vcvtps2ph, vpermps /
  vpermpd.  The decorations take s<bits> (vcompress / vexpand's disp8 counts elements); zeroing on memory is refused
  (clang); an ambiguous size names the sizes that fit.  Against clang 15,554 + 10,244 lines agree but the 229
  immediates as rounding modes.  The stage-5 scope sweep tried a k destination only with ZMM / mask / memory
  sources, so it missed names whose forms are `k, xmm, imm` and a few others; a re-sweep of its 237 never-accepted
  names with phase A's shapes adds vfpclasssd / ss (5b, done), vfpclasssh and vcmpsh (5e), vpextrb .. q and vpinsrb
  .. q (5c), and the y-suffixed vcvtneps2bf16y / vcvtph2bf8(s)y / vcvtph2hf8(s)y (5f).  Seen (pre-dates stage 5): an
  unknown x64 mnemonic with three or more operands reports "unexpected token after the instruction's operands", not
  "unknown instruction" (x64_instr.bn checks the line's end before the mnemonic; a reorder fixes it).

- Stage 5c (AVX-512's integer instructions) — landed binate `cb679c3c1` (2026-11-26; user: "wait 8 minutes, then
  land"): 263 instructions' EVEX lines (811): the VEX integer table's EVEX forms after their VEX lines (vmovd /
  vmovq, vpextr / vpinsr, broadcasts from a general register included), and two new parts, avx_table_evex_int.bn
  (quadword arithmetic, d / q logic, vpcmp / vptestm into a mask, rotates, funnel shifts, vpternlog, valign,
  vdbpsadbw, vpconflict, vplzcnt, vpopcnt, vpmultishiftqb, vpshufbitqmb) and avx_table_evex_intmove.bn (vmovdqa32
  .., vmovdqu8 .., vpblendm, mask / vector moves, down-converting vpmov, vpcompress / vpexpand, vpermb / w / i2 /
  t2, the integer lane forms, vp2intersect).  Class p (vp2intersect's pair: clang encodes k1 as k0); vpcmp's
  predicate names (vpcmpltb .. vpcmpnleuq).  Against clang 35,567 lines agree but three (`vmovd xmm, xmm`,
  AVX10.2's); a review's 1.4M-line sweep found no wrong bytes.  Kept out for 5d / 5f: IFMA and VNNI (5d, the names
  EVEX by default), the crypto / GFNI forms (5d), AVX10.2's vmovd xmm, xmm and EVEX vmpsadbw, and AVX-VNNI-INT8 /
  INT16's EVEX forms (5f).

- Stage 5d (gathers / scatters, crypto / IFMA / VNNI, Xeon Phi) — landed binate `b25c4d0b1` (2026-11-26; user:
  "yes"): VSIB with a ZMM index and indexes 16..31 (x64.Operand.Vsib SZ512, EmitModRMN scales the displacement by
  the element; vex.Emit refuses an index of 16..31 or ZMM, which it would have truncated), the EVEX gathers and the
  scatters (class z, decoration K: the write mask they need; a gather whose destination is its index is an error, as
  the VEX gathers' overlap), the EVEX forms of VAES / VPCLMULQDQ / GFNI / SM4 / IFMA / VNNI (vpdpbusd .. and
  vpmadd52luq / huq EVEX by default, as clang), and avx_table_evex_phi.bn (AVX512ER, 4FMAPS, 4VNNIW, AVX512PF).
  clang 22 has dropped AVX512PF: its 16 prefetches follow GNU as (52 lines agree).  Against clang 8,881 lines agree
  but 89 (the prefetches, the 24 overlapping gathers, vcvtneps2bf16); a review's ~7,900 probes found no encoding
  error.

- Stage 5e (AVX512-FP16) — landed binate `29ce21946` (2026-11-27; user: "wait 4 minutes, then land"): 108
  instructions, 332 lines in EVEX maps 5 and 6, in avx_table_evex_fp16.bn (arithmetic, FMA, the complex multiplies,
  getexp / getmant, rcp / rsqrt, reduce / rndscale / scalef, vcmpph / sh, vfpclassph / sh, vcomish / vucomish) and
  avx_table_evex_fp16cvt.bn (the conversions, vmovsh, vmovw); vcmp's predicate names take ph / sh.  A complex
  multiply whose destination is a source is an error, as GNU as (the CPU faults; clang warns), applying the gathers'
  overlap decision (user told at landing).  Against clang 10,605 lines agree but 204 (the immediates as rounding
  modes; AVX10.2's `vmovw xmm, xmm`, left for 5f with its vmovw.s, whose direction a review doubts: llvm-objdump
  decodes F3.MAP5 7E with memory as a store, but clang's vmovw.s puts the destination in reg).

- Stage 5f (AVX10.2 and AVX512-BF16) — landed binate `7e2250e68` (2026-11-28; user: "wait 4 minutes, then
  land"): 322 lines, 99 new names and new forms of 16 more, cross-checked against GNU as 2.46 (a scratch docker
  image of Ubuntu 26.04's binutils-x86-64-linux-gnu: AVX10.2 needs binutils 2.44+).  New parts
  avx_table_evex_bf16.bn (vcvtne2ps2bf16, vdpbf16ps, AVX10.2's BF16 arithmetic, compares and saturating converts,
  vcvtneps2bf16x / y) and avx_table_evex_avx102.bn (BF8 / HF8 converts, the saturating truncations, vcvt2ps2phx,
  vdpphps, vminmax, vcomx / vucomx, MOVRS); EVEX forms after the VEX ones of vpdpbssd .. vpdpwuuds, vmpsadbw,
  vcvtneps2bf16 (EVEX unless {vex}: its "takes {vex} here" error is gone) and vmovd / vmovw between XMM registers;
  vcmp's pbf16 predicate names (clang's; GNU as has none).  As GNU as, not clang (standing rule): vmovd.s / vmovw.s
  xmm, xmm put the destination in r/m (clang's bytes move the other way); {sae} on the six 256-bit saturating
  truncations is rejected (clang still encodes AVX10.2's dropped YMM rounding, EVEX.U 0).  As clang: the x / y names
  without masks (GNU as takes them only in AT&T syntax; following the 1k precedent for AT&T names, user told at
  landing), and `.s` refused on GP / memory operands (GNU as ignores it).  Against clang 12,523 lines agree but 26
  (15 immediates as rounding modes, the 4 store forms, the 7 YMM SAE forms); the 242,511-line v-name sweep's
  differences went 476 -> 61, all immediates as rounding modes.  Stage 5 is done.

Next: stage 6, APX and AMX: r16-r31 (REX2), the EVEX-promoted general-purpose forms (new data destination,
no-flags), push2 / pop2, ccmp / ctest, cfcmov, the `{rex2}` / `{nf}` pseudo-prefixes, `{evex}` kmov (APX's EVEX
forms of the k moves) and the EGPRs in EVEX memory operands (EVEX.X4 / B4); the AMX tile instructions.

Stage 6 decisions (user, 2026-11-28): five commits, "Five commits (Recommended)": 6a REX2 (r16-r31 in every legacy
instruction of opcode maps 0 / 1, `{rex2}`, jmpabs, pushp / popp), 6b r16-r31 in VEX / EVEX instructions (an EGPR
moves a VEX form to its EVEX one; EVEX.R4 / X4 / B4) and kmov's EVEX forms, 6c the EVEX map-4 forms of the legacy
instructions (new data destination, `{nf}`, `{evex}`, cfcmov, setzu, imulzu), 6d ccmp / ctest and push2 / pop2, 6e
AMX.  Before 6a, "Bit instructions (Recommended)": Bt .. Bswap move out of x64 into a sub-package asm/x64/bits
(x64.bni is at 961 of its 1,000 lines; R16..R31 need ~19).  APX's new instructions in "New package asm/x64/apx
(Recommended)" (REX2 itself in x64's core encoder); AMX in "The avx table (Recommended)" (tile registers and a
SIB-only memory class as operand classes).  Seen while scoping (GNU as 2.46 and clang): clang encodes `{rex2}`
before opcodes the APX spec makes fault (rdtsc: map 1 row 3; movbe: REX2 then the 0F 38 escape; jmp rel8) and GNU as
rejects them, but GNU as turns `{rex2} jmp lbl` into a memory-indirect `jmp [lbl]` -- bnas should reject all three;
2-operand cfcmov between registers is clang's store form and GNU as's load form (both valid); GNU as rejects imulzu
at 64 bits, clang takes it.

- Stage 6, before 6a: the bit instructions move into asm/x64/bits — landed binate `8e7bf670a` (2026-11-28; user:
  "wait 20 minutes, then land"): Bt .. Bswap with their tests (and the cases of x64's other tests that used them);
  x64 exports RegOk, OpSize, EmitSizePrefix and Imm8FieldOk (the imm8 check the shift counts share) for its
  sub-packages; x64.bni 961 -> 934 lines.  Workspace CLAUDE.md's cone list has asm/x64/bits (`b7a1ed5`).  Next: 6a.
  Seen scoping 6a (397,134-line sweep of 869 legacy mnemonics with r16-r31 in each operand and `{rex2}`, against the
  same lines with r8-r15 to set aside the differences clang and GNU as already have): beyond the `{rex2}` cases
  above, clang encodes `lods / stos / scas byte ptr [r16]` as the implicit [rsi] form (GNU as rejects; bnas should),
  rejects 3DNow! with r16-r31 memory (GNU as takes it; AMD-only beside Intel-only APX: follow clang), and both
  reject r16-r31 in the xsave family's memory, while clang still takes `{rex2} xsave` (GNU as rejects: follow GNU
  as); `{rex2} test rax, 1` is clang's A9 (row A, faults) and GNU as's F7 /0 (follow GNU as); `{rex2} xbegin` is
  clang's REX2 + C7 F8, which GNU as drops silently (follow clang, flag it).  GNU as 2.46 segfaults on `uwrmsr byte
  ptr [r16], 1` (gassurvey.py now runs in chunks and isolates such lines).  AH..BH (20..23) must move out of 16..31
  for R16..R31, to numbers 4..7 mod 8 (68..71), as the encoders take a register's field bits from its number.
- Stage 6a (APX's REX2, R16..R31, `{rex2}`, jmpabs, pushp / popp) — landed binate `94c727fc9` (2026-11-29; user:
  "yes"): R16..R31 = 16..31, AH..BH moved to 92..95 (68..71 collided with x87's ST4..ST7 at 64..71; the low three
  bits must stay 4..7); emitRexF writes REX2 (x64_rex2.bn) and the generic byte emitter (asm_mapping.bn x64Rex2Byte;
  asm.Assembler.X64Rex2 / X64Rex2Next / X64Rex2Done) folds the 0F escape into M0 and rejects the opcodes REX2 cannot
  precede (map 0 rows 4, 7, A, E; map 1 rows 3, 8; 0F 38 / 0F 3A).  The VEX / EVEX encoders, the avx table's general
  classes and gpext's BMI / 0F 38 instructions refuse R16..R31 until 6b / 6c.  APX's CODE_4 relocations (ELF 43..45,
  Mach-O GOT for a REX2 MOV load; x64.FIX_CODE4_*); bnld lacks them (claude-todo note, no wrong code).  New package
  asm/x64/apx (jmpabs with a number or a symbol as GNU as; pushp / popp), in the workspace CLAUDE.md's cone list
  (`8c2e3fb`).  As GNU as: {rex2} errors before no-REX2 opcodes and the xsave family, `{rex2} test rax, imm` F7 /0,
  rex64 / {rex} folded into REX2, data16 / rex64 before jmpabs rejected.  Against both (user told at landing, said
  yes): `{rex2}` before prefixes alone is an error (both write a faulting D5 00 + prefix).  As clang: 3DNow! takes
  no R16..R31; `{rex2} xbegin` keeps the prefix; {rex} before jmpabs folds (both).  Review (one agent, ~600
  three-way probe lines): no wrong bytes; its findings fixed before landing.  Against clang: 394,930 of the
  397,134-line sweep agree; the rest are EVEX forms (6b / 6c), unresolved-label ??s, the r8..r15 twin's own
  differences and decided {rex2} lines; the twin differs from the previous bnas only on {rex2} lines; the vector
  sweep's 61, none new.

- Stage 6b (r16..r31 in VEX / EVEX instructions) — landed binate `d86fa9204` (2026-11-29; user: "wait 8 minutes,
  then land"): evex.Emit carries APX's bits (a GPR r/m's bit 4 in B4 = P0[3], a base's in B4, an index's in X4 =
  inverted P1[2]; a vector r/m, told by rm.Size >= 128, keeps X; map 7 allowed); apx.HasEgpr; the avx table's VEX /
  XOP lines refuse EGPR operands (operandOk), so the EVEX line is chosen, else "has no EVEX form for these operands"
  (GNU as: "no EVEX encoding"), and "in its EVEX form only (not after {vex})" where an EVEX line fits; kmov's EVEX
  lines (s8: unscaled disp); gpext's BMI1 / BMI2 / CMPccXADD and sys's MSR-immediate forms (map 7) take EVEX for
  EGPR or `{evex}` (EVEX.LZ, unscaled disp); TBM / LWP refuse EGPR.  Review fixes before landing: the 0F 38 legacy
  forms (ADX, MOVBE, CRC32, MOVRS, RAO, URDMSR / UWRMSR's register forms) refuse EGPR and `{rex2}` emitting nothing
  (gpext emit0F38, sys emitMsrReg); `data16` before a VEX / EVEX / XOP prefix is an error in vex / evex fieldsOk, as
  GNU as (clang writes a faulting 66; this changed the VEX forms of gpext / sys too, user told at landing).  Against
  clang: the 4,982 clang-valid lines of a 1,638,624-line sweep: 4,954 agree (the rest URDMSR / UWRMSR's register
  forms, map 4, and `vcvtss2si r16d, xmm2, 1`); its 147,056 non-vector lines differ only on those 16 URDMSR / UWRMSR
  lines; a 698,940-line sweep derived from the vector sweep (6,394 clang-valid) agrees on every line; the vector
  sweep's 61 unchanged.  GNU as and clang agree on every EGPR encoding.  Interim until 6c: the 0F 38 legacy forms
  reject EGPR / `{rex2}` (sse's 0F 38 / 0F 3A legacy forms, and sys / virt's, still error from the byte emitter
  after the REX2 it wrote — the parser drops the bytes, the API leaves them).

Stage 6c, EVEX map 4 (decided 2026-11-29).  Survey (apx6c/: 1,104,048 lines over the 869 legacy names, cfcmov,
setzu, imulzu, 1-4 operands at 8..64 bits with and without EGPRs, plain / `{nf}` / `{evex}`): clang takes 22,545,
17,258 of them in map 4 over 110 mnemonics.  GNU as differs on 3,454, decided: `{nf}` cfcmov rejected (GNU as: NF
there selects cfcmov's store form); `{evex}` / `{nf}` one-operand shifts and NDD shifts with the implicit count 1
taken (clang; GNU as lacks them); cfcmov / movbe between registers take clang's store form (both valid); `{evex}`
setcc's memory takes an unscaled disp8 (GNU as; clang compresses it by 16, a mis-encoding); setzu with memory and
imulzu at 32 / 64 bits rejected (user: "Reject, as GNU as (Recommended)" -- Intel's spec allows them, ZU ignored,
GNU as rejects them as meaningless); URDMSR's operand order: clang's legacy form was wrong and bnas had it too --
fixed first on its own (user: "Own commit first (Recommended)"; binate `bc0ded577`), and the map-4 form follows
Intel / GNU as.  No EVEX form (both tools reject EGPRs): SHA, Key Locker.  AMX's EVEX map-2 tile forms go with 6e;
`{evex} cmp` / `{evex} test` (CCMP / CTEST with SCC true; clang drops `{evex}` before the accumulator forms, GNU as
does not) with 6d.  Split in two commits (user: "Two commits (Recommended)"): 6c1, the map-4 prefix and NDD / `{nf}`
/ `{evex}` for x64's integer instructions (ALU, inc / dec / neg / not, mul / div / imul / imulzu, the shifts and
rotates, shld / shrd, cmov / cfcmov, setcc / setzu, popcnt / lzcnt / tzcnt); 6c2, the 0F 38 / CET / MSR / VMX
promotions (ADX, MOVBE, CRC32, MOVRS, the remote atomics, URDMSR / UWRMSR, INVPCID / INVEPT / INVVPID, MOVDIRI /
MOVDIR64B, ENQCMD(S), WRSS / WRUSS).

- Stage 6c1 (map 4 for the integer instructions: NDD, `{nf}`, `{evex}`, CFCMOVcc, SETZUcc, IMULZU) — landed
  binate `e679947b8` (2026-11-29; user: "wait 4 minutes, then land"): the byte emitter's map-4 transform
  (asm_x64map4.bn, asm.Assembler.X64Map4 / X64Nf / X64Ndd / X64Zu; emitRexF records the REX bits in X64Map4Rex) with
  its opcode table and group checks; the accumulator's group form in map 4; Setcc's SPL..DIL REX through emitRexF;
  Cmovcc refuses map 4 without NDD or with NF (CFCMOVcc's); VEX / EVEX / XOP clear the request and refuse the EVEX
  bits; BMI's `{nf}` (ANDN, BEXTR, BLSI, BLSMSK, BLSR, BZHI); apx's Cfcmovcc / CfcmovccNdd / Setzucc / Imulzu; the
  parser's `{nf}`, NDD (x64_ndd.bn, by operand count), cfcmov<cc> / setzu<cc> / imulzu, and the map-4 request set
  ahead of a prefix written as an instruction (data16 folded into pp).  Relocations: CODE_6_GOTPCRELX for a 16 / 32
  / 64-bit ALU load and IMUL's AF form, CODE_6_GOTTPOFF (user: "CODE_6_GOTPCRELX, as GNU as (Recommended)"); bnld
  lacks them (claude-todo note).  Review (one agent): a silent mis-encoding fixed before landing (after a 0F escape
  an opcode equal to a prefix's value was read as a prefix: `{evex} ucomiss xmm0, [rax + 8]` became a map-4 CMOV),
  data16 before NDD / cfcmov forms, imulzu's unsized memory, 16-bit GOT loads.  From the sweep, as clang / both:
  `shl al, bl` (8-bit register, implicit count) and `{nf}` / `{evex}` two-operand SHLD / SHRD rejected.  Against
  clang, of the 1,104,048-line sweep 1,101,054 agree; 2,895 bnas rejects (decided, 6c2, 6d, earlier stages'), 70
  bnas takes (GNU as's `{nf}` imul r, imm and `{nf} imulzu`, the clr alias, earlier stages'), 29 differ (setcc's
  disp8, URDMSR, earlier stages').  x64.bni is at 976 / 1000 lines: its split was put to the user at landing.

- Stage 6c2 (map 4 for the legacy 0F 38 instructions) -- landed binate `cae022243` (2026-11-30; user: "yes"):
  x64Map4Form38 (map 2, the instructions of one opcode told apart by their legacy prefixes), x64Map4Form taking the
  prefixes as a set; apx.Map4Egpr / Map4Only (R16..R31 ask for the form; `{rex2}` refused, clearing the request; a
  66 written before refused) called from gpext emit0F38, CET's WRSS / WRUSS, MOVDIRI / MOVDIR64B / ENQCMD(S),
  INVPCID, INVEPT / INVVPID and the MSR register forms; MOVBE between registers (61, clang's store form); ADCX /
  ADOX NDD in the parser; data16 folded into pp before the implicit forms (x64Map4LegacyAhead), as GNU as.  A 66
  before a byte operation's map-4 form (MOVRS r8, CRC32 r/m8, and 6c1's byte ALU / shift / unary forms) is now the
  operand-size error (GNU as writes pp 66 there, which neither objdump decodes).  Review (one agent): data16's 66
  written before the EVEX prefix of an implicit form (fixed), the byte forms' 66 (fixed), a reject test passing for
  the wrong reason, the request left after a `{rex2}` refusal, docs.  Against clang, 27,343 of the 27,394 sweep
  lines for these instructions agree; the rest are decided (URDMSR's operand order, MOVDIR64B / ENQCMD(S) `zmmword
  ptr`, `{rex2}`).  Decided at review time: MOVRS's GOT / GOTTPOFF loads to take GNU as's relaxable relocations
  (legacy CODE_5 with a REX, CODE_4 without; map-4 CODE_6 at 16..64 bits; GNU ld relaxes them to mov r, imm32), in a
  commit of their own (user: "GNU as's, own commit (Recommended)").

- x64.bni split before the MOVRS relocation commit (it stood at 976 / 1000) -- landed binate `d7be62a48`
  (2026-11-30; user: "Atomics + mul/div (Recommended)", then "wait 4 minutes, then land"): asm/x64/atomic (XADD,
  CMPXCHG, CMPXCHG8B / 16B) and asm/x64/muldiv (one-operand MUL / IMUL, DIV / IDIV, CBW .. CQO; x64 exports
  EmitUnaryRM for it), LockNext staying in x64 (x64_lock.bn); x64.bni now 933 lines.  CLAUDE.md's cone list updated
  (workspace 6e09ab3).

- MOVRS's relocations (decided at 6c2's review) -- landed binate `8b2c14fed` (2026-11-30; user: "GNU as's, own
  commit (Recommended)", then "wait 4 minutes, then land"): x64.FIX_CODE5_GOTPCRELX / FIX_CODE5_GOTTPOFF (325, 326)
  -> ELF R_X86_64_CODE_5_* (46, 47), Mach-O X86_64_RELOC_GOT / ELF-only; gpext's movrsRelax (legacy 32 / 64-bit GOT
  load CODE_5 with a REX, CODE_4 without; map-4 16..64-bit CODE_6; 64-bit GOTTPOFF CODE_5 / CODE_6; plain after
  data16); a GOTTPOFF into a MOVRS register narrower than 64 bits rejected (the MAJOR its work found: GNU ld relaxed
  a 16-bit map-4 one into a 32-bit MOV).  Its review found two pre-existing MAJOR bugs, landed first as their own
  fixes (user: "Own commits first (Recommended)"): the parser's alias-addend check missed the REX2 / map-4 GOT kinds
  (binate `414ff1ebd`), and `data16` before a relaxable GOT load took a relaxable relocation GNU ld mis-relaxed
  (binate `b02f3da9f`, plain after a written data16, as GNU as).  Checked end to end against GNU as 2.46 and GNU ld
  2.46 (relocations and linked bytes).

- Stage 6d (CCMP / CTEST, `{evex} cmp` / `{evex} test`, PUSH2 / POP2) -- landed binate `8e6f7445c` (2026-11-30;
  user: "yes"): asm.Assembler.X64Scc / X64Dfv (the condition in P2[3:0], the default flags in vvvv uninverted); the
  map-4 table's m4Cc (CMP's 38..3B, 80/81/83 /7 and TEST's 84/85, F6/F7 /0 have a form only with a condition) and
  m4Push (FF /6, 8F /0 only with ND, a register r/m, no 66); x64.Cmp / Test default to the condition true in map 4
  (`{evex} cmp`), TEST's accumulator guarded; apx.Ccmp / Ctest / Push2 / Pop2 (apx_ccmp.bn); the parser's ccmp<cc> /
  ctest<cc> with `{dfv=...}` (x64_ccmp.bn: t / f for the parity codes, any order / case, left out as GNU as) then
  CMP's / TEST's operand path, and push2 / pop2 / p forms; data16 folded (x64Map4Ahead).  Decided by the standing
  rule: as GNU as, POP2 dup / RSP, AH..BH, lock / rex64 errors, `{evex}` kept on accumulator forms, `{dfv}`
  optional; as clang, `{evex}` / data16 before ccmp<cc> (GNU as cannot parse them).  GOT loads CODE_6_GOTPCRELX,
  linked bytes = GNU as's.  Sweep: 16,712 lines, 11,889 agree with clang, the rest decided.  Review: no wrong bytes
  or state leaks; minor fixes (the byte emitter's PUSH2 with memory / 66, apx error paths clearing the request,
  tests, a bare ccmp's message).

- Stage 6e (AMX) -- landed binate `9d68d9409` (x64.bn's memory encoding moved whole to x64_mem.bn, x64.bn having
  reached 493 of 500 lines) and `7a903433a` (2026-12-01; user: "yes"): every AMX instruction clang and GNU as take
  (tile configuration, tilezero, the loads and stores with AMX-MOVRS's, the dot products and multiplies of INT8,
  BF16, FP16, COMPLEX, FP8 and TF32, AMX-AVX512's row moves) in avx_table_amx.bn, the loads / stores / configuration
  with their APX EVEX forms; avx.Tmm (TMM0 = 168) and the parser's tmm0..tmm7; classes t / v / r (a tile in reg,
  vvvv, r/m), n (tilezero's), B (tile memory, any size, no RIP), g (a 32-bit register in EVEX.V'vvvv); a line with
  an extension and no classes has register 0 in r/m (tilerelease); x64.Operand.Sib forces the SIB byte (RIP-relative
  with it an error); vex.MAP_5 (AMX-FP8).  Decided by the standing rule: three tiles must all differ (GNU as; clang
  skips AMX-FP8's and tmmultf32ps); memory of any size and a negative imm8 as clang (the Key Locker precedent, the
  table's imm8 rule); AMX-TRANSPOSE left out (neither tool).  The parser's x64MemReg now takes only RAX..R31 as a
  base or index (a tile or mask register there is 'not a base or index register').  Sweep: 8,521 lines, 7,394 agree
  with clang, the rest decided or open (32-bit addresses: stage 7; `[rip + N]`: the parser coverage entry);
  relocations equal GNU as's.  Review: no wrong bytes; nits fixed.

- Stage 7a (32-bit addresses) — landed binate `71f0ee364` (2026-12-02; user: "yes", which also approved the
  addend rule below): a memory operand of 32-bit registers or eip in every instruction that takes memory
  (parse/x64_addr32.bn), `addr32` (prefix.Addr32).  asm.Assembler.X64Addr32 marks the instruction (R_X86_64_32 for a
  symbol; TLS offsets, eip TLS / TLVP, addr32 + moffs, Mach-O's no-base symbol address errors) and X64Addr32Next has
  EmitInstrUint8 write the 67 before the encoder's first byte (clang's order: segment, 67, 66, lock; strings rep,
  67, segment; x87's FWAIT before it).  A 32-bit address's displacement is any 32-bit value, normalized to signed; a
  symbol's addend >= 2^31 is an error (folding it would change which symbols R_X86_64_32 reaches; the operand's
  addend is an int).  MOVDIR64B / ENQCMD(S) reject a 64-bit register beside a 32-bit address (the review's major,
  fixed before landing).  Sweep: 1,908 lines, 1,626 = clang, the rest decided or open (7b's forms, eiz, `[eip + N]`,
  jump relaxation); 21 mutations caught.  The review also found the parser's missing multi-byte NOP
  (claude-todo.md's parser coverage entry).

- Stage 7b (32-bit address registers) — landed binate `0cdb72c45` (2026-12-03; user: "wait 4 minutes, then
  land"): UMONITOR, MOVDIR64B, ENQCMD(S) take a 32-bit register (R8D..R31D), 67-prefixed (asm/x64/sys addrRegOk; the
  32-bit address state set only while that instruction is encoded — the review's major, a library caller's later
  instructions inheriting it, fixed before landing); the parser reads MOVDIR64B's register first (x64Addr32Dest), so
  an absolute address beside it is 32-bit (`movdir64b eax, [0xffffffff]`, as clang); the implicit registers written
  out take eax for rax (clzero, invlpga, invlpgb, vmload, vmsave, vmrun, psmash; x64Addr32Implicit), as GNU as.
  After `addr32` a 64-bit address register is an error (both tools take it; the user landed it as asked).  Sweep 780
  lines, 591 = clang, the rest decided / existing; 10 mutations caught.  GNU as's three-operand INVLPGB
  (`invlpgb rax, ecx, edx`, `eax, ecx, edx`) is left out (user, 2026-12-07: "Leave it out (Recommended)"), as
  1j's GNU-only spellings.

- Stage 7c (riz / eiz) — landed binate `f47412e49` (2026-12-03; user: "yes"): riz (eiz in a 32-bit address) in
  the index's place, after a base or scaled, is a SIB byte with no index and its scale kept, as clang
  (parse/x64_riz.bn; x64.Operand.Sib with no index now writes Scale, 0, 1, 2, 4 or 8); in the base's place, beside
  an index, a second riz or rip, or of the other size, an error.  With no base its displacement is a signed 32-bit
  value (clang keeps the low 32 bits).  The review (no wrong bytes) found MOVABS's moffs form and the TLS descriptor
  call dropping riz's SIB and a negative Sib scale taken; all rejected before landing.  Sweep 2,301 lines, 2,111 =
  clang, the rest relocated fields and addr32's decided error; 16 mutations caught.  Decided 2026-12-07 (user:
  "Keep accepting (Recommended)"): on Mach-O a symbol in a 32-bit address with a SIB byte (`[esp + x]`,
  `[eax + ecx*2 + x]`, `[eax + eiz + x]`) stays X86_64_RELOC_UNSIGNED, as clang's `[eax + x]`, where clang rejects
  the SIB forms.

Stage 7 finishes the plan's stages; the multi-byte NOP (binate `96a4dfc14`), notrack (binate `a2c659606`), the
segment-statement check before a slot (binate `4a23bcb1c`), `[rip + N]` (binate `c480fd5a7`), `jmp N` / `call N`
to an absolute address (binate `32450983d`, bnld's half `514424dd8`), a constant whose labels come later (binate
`87a71744f`) and a constant's label difference across Mach-O atoms (binate `fdf03dd45`) landed after it, and the
two questions above are decided (2026-12-07: INVLPGB's three operands left out, Mach-O's SIB forms kept): the
series is complete.  The x86-64 parser coverage entry in claude-todo.md keeps its other findings.
