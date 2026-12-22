# Plan: thread-local storage — assembler and bnld

Item (5) of `plan-aa64-asm-symbols.md`'s remaining work ("TLS, staged"; scope, user 2026-10-09: "All,
staged" — TLS sections and symbols plus every operator in the assembler and both writers, verified
against clang, then bnld: PT_TLS / thread-pointer layout and LE / IE / TLSDESC resolution in static and
dynamic ELF links, and Mach-O TLV).  Nothing exists today: the assembler rejects the `.tdata` / `.tbss`
names (`asm.SetSection`), `%tls_object` and every TLS operator; bnld reads `.tdata` as plain data,
`.tbss` as plain bss and an STT_TLS symbol as a plain address (claude-todo: "bnld: an input symbol's ELF
type is ignored"), and rejects every TLS relocation as unsupported, so a C object using `__thread`
cannot be linked by bnld on any target.

## What clang emits (clang 21, 2026-10-17; `__thread` C, -O1)

- ELF sections: `.section .tdata,"awT",@progbits` and `.tbss,"awT",@nobits` (SHF_TLS).  Every symbol
  in a TLS section is STT_TLS, `.type x,@object` included (the mapping symbols too), and an undefined
  symbol a TLS operator refers to is STT_TLS.
- aarch64: non-PIC LE `add :tprel_hi12:` / `:tprel_lo12_nc:`, IE `adrp :gottprel:` /
  `ldr :gottprel_lo12:` for an extern; PIC TLSDESC `adrp :tlsdesc:` / `ldr :tlsdesc_lo12:` /
  `add :tlsdesc_lo12:` / `.tlsdesccall` / `blr`.  Plus the operators listed in `plan-aa64-asm-symbols.md`
  3d (`:tprel_g2:` …, `:dtprel_*:`, `:gottprel_g1:` / `_g0_nc:`, `:tlsdesc_auth*:`).
- x86-64: LE `%fs:x@TPOFF`, IE `x@GOTTPOFF(%rip)`; PIC GD `leaq x@TLSGD(%rip), %rdi` /
  `callq __tls_get_addr@PLT`; LD `@TLSLD` / `@DTPOFF`; `-mtls-dialect=gnu2` TLSDESC `@tlsdesc` /
  `call *x@tlscall(%rax)`.
- arm32: TP from `mrc p15, 0, rN, c13, c0, 3`; LE `.long x(TPOFF)`, IE `.long x(GOTTPOFF)-(…)`, PIC
  GD `.long x(TLSGD)-(…)` + `bl __tls_get_addr`; LD `(TLSLDM)` / `(TLSLDO)`; TLSDESC `(TLSDESC)` /
  `(TLSCALL)` / `.tlsdescseq` (clang rejects `-mtls-dialect` for arm32; the assembler forms exist).
- Mach-O (arm64 and x86-64): `__DATA,__thread_data,thread_local_regular` holds `x$tlv$init`;
  `.tbss x$tlv$init, size, align` (zerofill); `__DATA,__thread_vars,thread_local_variables` holds each
  variable's descriptor (`.quad __tlv_bootstrap`, `.quad 0`, `.quad x$tlv$init`); code loads the
  descriptor with `adrp x0, _x@TLVPPAGE` / `ldr x0, [x0, _x@TLVPPAGEOFF]` (x86-64 `movq _x@TLVP(%rip)`)
  and calls through its first word.

## Stages (each a reviewed, landed commit or two)

Progress: stage 1 — landed binate `08e9b84b1` (2026-10-17).  bnld rejects thread-local storage in an input
until stages 5–9 link it — landed binate `4d91dc223` (2026-10-17).  Stage 2a — landed binate `54d587043`
(2026-10-17); 2b — landed binate `7df7a13b2` (2026-10-18; deliberate rejects beyond the design: `.tlsdesccall`
must be followed by `blr` / a `blra*`, and no addend on a slot or descriptor reference); 2c — landed binate
`0b78c67a8` (2026-10-18; `@TLVPPAGEOFF` on `ldr Xt` only, which is all ld64 links there).  Stage 3 design below (2026-11-09); 3a — landed binate `ed7d60e28` (2026-11-09); 3b — landed binate `d7a1706fc` (2026-11-09; also rejected: a
call or jump through a thread-local slot, and a datum's addend mixing + or - with | ^ & << >>).  The
alias-addend MAJOR the 3b review found — fixed, binate `007aabfb8`; 3c — landed binate `858380bd5` (2026-11-10; `@TLVP` on
`mov r64` only: a `lea` links into a crash, see below).  Stage 3d design below (2026-11-10); 3d1 — landed binate `1685462f9` (2026-11-10; also: a number
after `offset` is that immediate, as clang takes a constant's name there); 3d2 — landed binate `ab5e933e5`
(2026-11-11; also: several bracket groups, `rip` anywhere, CALL / JMP through `x[rbx]`).  Stage 3 is complete.
Stage 4 — landed binate `09981b734` (2026-12-08; the design below, with arm32's PIC operators; a location
subtracted after TLSGD, TLSLDM or TLSDESC, which clang rejects, reads as after GOTTPOFF).  Stage 5 — landed
binate `4a0c7ff01` (2026-12-08; the design below).  Stage 6a — landed binate `463a14a3d` (2026-12-08; the design
below).  Stage 6b — landed binate `7e70963b0` (2026-12-10; the design below).  Stage 7a1 — landed binate
`3726bd3e8` (2026-12-10; the design below).  Stage 7a2 — landed binate `b4e566f68` (2026-12-11; the design
below).  Stage 7b1 — landed binate `4a74f972f` (2026-12-11; the design below).  The rejection of descriptor
sequences that are not whole — landed binate `8870a1011` (2026-12-11; below).  Stage 7b2 — landed binate
`3bd84f131` (2026-12-11; the design below), after the scalar FP encoders' move to asm/aarch64/isa/fp
(binate `b024de531`), which made room in isa.bni.  Stage 7b3a — landed binate `90296cf76` (2026-12-14;
the design below, with the block's aligned start where GNU ld adds 16).  Stage 7b3b — landed binate
`46beaa2d5` (2026-12-15; the design below), its x0 follow-up binate `8f7c9d224` and stage 7b3c binate
`03e624646` (2026-12-15; below).  Stage 7c1 — landed binate `5dff9a940` (2026-12-15; below).  Stage
7c2 — landed binate `571c471e2` (2026-12-15; below), completing stage 7.  Stage 8 — landed binate
`4bc3c6625` (2026-12-20; the design below).  Stage 9a — landed binate `ea6f0680c` (2026-12-22; the
design below).  Stage 9b — landed binate `9df9fc7f7` (2026-12-22; the design below), after the Mach-O
reader's relocation half moved to a file of its own (binate `ffee5b0ba`); stage 9 is complete.  Next:
stage 10.

1. **Assembler: thread-local sections and symbols** (all arches, both formats).  ELF: SHF_TLS (the `T`
   flag; `.tdata*` / `.tbss*` imply it, `.tbss*` NOBITS), `%tls_object` / `@tls_object` → STT_TLS, a symbol
   defined in a TLS section STT_TLS whatever its `.type`.  Mach-O: the `__thread_data` /
   `__thread_bss` / `__thread_vars` section types (`thread_local_regular` / `_zerofill` / `_variables`)
   and the `.tbss` directive.  Golden-checked against clang.
2. **Assembler: aa64 TLS operators** — the 3d list (LE, LD `:dtprel_*:`, IE, TLSDESC + `.tlsdesccall`,
   `:tlsdesc_auth:` / `_lo12:`), each operand form clang accepts, ELF relocations; Mach-O `@TLVPPAGE` /
   `@TLVPPAGEOFF`.  An undefined symbol a TLS operator refers to becomes STT_TLS.
3. **Assembler: x86-64 TLS operators** — `@TPOFF`, `@GOTTPOFF`, `@TLSGD`, `@TLSLD`, `@DTPOFF`,
   `@tlsdesc`, `@tlscall` (ELF), `@TLVP` (Mach-O).
4. **Assembler: arm32 TLS operators** — `(TPOFF)`, `(GOTTPOFF)`, `(TLSGD)`, `(TLSLDM)`, `(TLSLDO)`,
   `(TLSDESC)`, `(TLSCALL)`, `.tlsdescseq`.
5. **bnld ELF: the TLS segment and local-exec**, all three arches, static and dynamic links: merge
   `.tdata*` then `.tbss*` into one TLS template (PT_TLS; `.tbss` takes no address space in the RW
   segment), an STT_TLS symbol's value its offset in the template, and the LE relocations (aarch64
   TLSLE_*, x86-64 TPOFF32 / TPOFF64, arm32 TLS_LE32) resolved to thread-pointer offsets by each ABI's
   layout (variant I on aarch64 — TCB 16 — and arm32 — TCB 8; variant II on x86-64).  An STT_TLS symbol
   under a non-TLS relocation, or a TLS relocation against a non-TLS symbol, is an error.
6. **bnld: initial-exec** — a GOT slot per TLS symbol holding its TP offset (a constant for a definition
   in the executable; R_AARCH64_TLS_TPREL64 / R_X86_64_TPOFF64 / R_ARM_TLS_TPOFF32 for an import from a
   shared library, e.g. glibc's), and the IE relocations; relaxed to LE where lld relaxes.  On x86-64 these
   include the forms bnas writes for APX and MOVRS instructions: R_X86_64_CODE_4_GOTTPOFF (44, a REX2
   instruction's), CODE_5_GOTTPOFF (47, a legacy MOVRS's) and CODE_6_GOTTPOFF (50, a map-4 EVEX form's),
   relaxed to LE where GNU ld relaxes them, by rewriting the instruction's own opcode (its prefix left in
   place).  (User 2026-12-07: folded here from the x86-64 parser coverage entry's bnld findings.)
7. **bnld: general / local-dynamic and TLSDESC in an executable** — relaxed to IE / LE as lld does per
   arch (x86-64 GD / LD code rewrites, aarch64 TLSDESC; on arm32, lld's handling, checked first).  On
   x86-64 that includes R_X86_64_CODE_4_GOTPC32_TLSDESC (45), a REX2 `lea`'s, beside GOTPC32_TLSDESC.
8. **bnld scripted layouts**: a builder call (and script item) placing `.tdata` / `.tbss` with PT_TLS,
   for bare-metal images whose runtime sets the thread pointer.
9. **bnld Mach-O TLV**: `__thread_vars` / `__thread_data` / `__thread_bss` in the dynamic Mach-O writer
   (the S_THREAD_LOCAL_* section types, `__tlv_bootstrap` bound from libSystem), and the TLVP
   relocations (ARM64_RELOC_TLVP_LOAD_PAGE21 / PAGEOFF12, X86_64_RELOC_TLV).
10. **e2e**: C `__thread` (LE, IE, an import of glibc's TLS, PIC objects) linked by bnld and run on
    x86-64 / aarch64 / arm32 Linux (docker) and macOS; checked against the clang + lld build.

## Stage 2 design: the aa64 TLS operators (surveyed 2026-10-17, clang 21)

Commits: (2a) local-exec `:tprel_*:` and local-dynamic `:dtprel_*:`; (2b) initial-exec `:gottprel*:`,
TLSDESC `:tlsdesc*:` / `:tlsdesc_auth*:` and `.tlsdesccall`; (2c) Mach-O `@TLVPPAGE` / `@TLVPPAGEOFF`.

What clang accepts (each its own fixup kind; never resolved at assembly time):
- MOVZ / MOVN / MOVK / `mov` with `:tprel_g2:` `:tprel_g1:` `:tprel_g1_nc:` `:tprel_g0:` `:tprel_g0_nc:`, the
  same five `:dtprel_*:`, and `:gottprel_g1:` / `:gottprel_g0_nc:` (TLSLE / TLSLD / TLSIE_MOVW_*).  A MOVZ (and
  `mov`, at shift 0) with a checked (non-`_nc`) one is encoded as MOVN — the linker picks the opcode by the
  value's sign; a MOVK or a `_nc` keeps its opcode.  G2 on a W register is an error.  An addend is allowed.
- ADD (32- or 64-bit, not ADDS / SUB) with `:tprel_hi12:` (its `lsl #12` form), `:tprel_lo12:`, `:tprel_lo12_nc:`,
  the `:dtprel_*:` three, and `:tlsdesc_lo12:` (TLSDESC_ADD_LO12); written with '#', an optional `lsl #0|#12` as
  after `:lo12:` (`#:tprel_hi12:sym, lsl #12`, GCC's spelling; a HI12 is shifted either way).
- Every scaled-offset load / store, PRFM and the sign-extending loads, with `:tprel_lo12:` / `_nc` and
  `:dtprel_lo12:` / `_nc` — LDST8/16/32/64/128 by the access size; not LDUR, writeback or pairs.
- `:gottprel_lo12:` on an 8-byte transfer (LD64_GOTTPREL_LO12_NC; STR too, as `:got_lo12:`), `:tlsdesc_lo12:` on
  the 64-bit LDR (TLSDESC_LD64_LO12); ADRP `:gottprel:` / `:tlsdesc:`; the literal `ldr Rt, :gottprel:sym` in
  every form `:got:` takes (TLSIE_LD_GOTTPREL_PREL19); `.tlsdesccall sym` (TLSDESC_CALL on the next
  instruction); the PAuth `:tlsdesc_auth:` (ADRP) / `:tlsdesc_auth_lo12:` (ADD, 64-bit LDR).
- A symbol a TLS operator names is STT_TLS (clang's fixSymbolsInTLSFixups), and its relocation keeps it.

Deliberate rejects (clang accepts): a number after any TLS operator (clang folds the lo12 forms, `add x0, x0,
:tprel_lo12:5`, and errors on the MOVW ones); a TLS operator naming a symbol defined in a section that is not
thread-local (clang retypes the `.data` label STT_TLS — nonsense either way); `ldr Rt, :tlsdesc:sym` (clang
emits a plain R_AARCH64_LD_PREL_LO19, dropping the descriptor; taken since 7b2 as GNU as's
TLSDESC_LD_PREL19, the rule's "GNU as where clang mis-encodes"); any TLS operator on Mach-O (ELF-only, as the
MOVW group).

## Stage 3 design: the x86-64 TLS operators (surveyed 2026-11-09, clang 22, Intel syntax)

Commits: (3a) on ELF, the operators in a memory operand, segment overrides, and the `data16` / `rex64` /
segment prefix instructions; (3b) `@tlscall`, with the CALL / JMP through memory it needs, and the operators in
data directives; (3c) Mach-O `@TLVP`; (3d) the operators in the positions the x86-64 parser reads for no symbol
yet — an immediate (`offset x@TPOFF`), GCC's `x@gottpoff[rip]` (`disp[base]`) and a bare `x@TPOFF` operand with
no segment override — built with the plain-symbol forms of those positions (x64 parser coverage, the item after
this stage).

What clang accepts (each its own fixup kind, never resolved at assembly time; operators case-insensitive):
- `@TPOFF` / `@DTPOFF` (R_X86_64_TPOFF32 / DTPOFF32, absolute, the addend kept) as a memory operand's
  displacement, with or without base and index (`[rax + x@TPOFF + 8]`, `[rbx + rcx*4 + x@DTPOFF]`, `[x@TPOFF]`
  the absolute [disp32]), always a disp32 (mod=10, or SIB 0x25), in any instruction taking memory.
- `[rip + x@GOTTPOFF]` / `@TLSGD` / `@TLSLD` / `@tlsdesc` (R_X86_64_GOTTPOFF / TLSGD / TLSLD /
  GOTPC32_TLSDESC, PC-relative: addend -4, less any immediate after the field), in any instruction taking memory.
- `call qword ptr [rax + x@tlscall]` (ff 10; R_X86_64_TLSDESC_CALL at the instruction's first byte, addend 0).
- A segment override `es: cs: ss: ds: fs: gs:` before a memory operand (after its size), bracketed or a bare
  displacement (`qword ptr fs:0`, `fs:x@TPOFF`, GCC's spelling), its prefix (26 2E 36 3E 64 65) emitted first,
  before 66 and REX; and `data16` (66), `rex64` (48) and the six segment names as instructions of their own,
  alone or before another on the line (`data16 data16 rex64 call __tls_get_addr@PLT`), emitted as written.
- Data: `.uint32` / `.int32` `x@TPOFF` / `x@DTPOFF` (TPOFF32 / DTPOFF32), `.uint64` / `.int64` (TPOFF64 /
  DTPOFF64), with an addend.
- `offset x@TPOFF` / `@DTPOFF` as an imm32 (TPOFF32 / DTPOFF32): mov r32 (B8+r), mov r64 (C7 /0), the ALU
  group's 81 /n, push (68), imul r, r/m, imm32 (69) — never an imm8 form.
- Mach-O: `[rip + _x@TLVP]` (X86_64_RELOC_TLV, pcrel, 4 bytes, extern; the field 0) — ld64 links it on
  `mov r64` and rejects `add` ("GOT load fixup does not point to a movq instruction"); on `mov r32` or with an
  addend it links and the program crashes.  (Corrected 2026-11-10 by the 3c review: `lea r64` links too, but for a
  variable a dylib defines ld64 points it at a slot holding the descriptor's address and the call through it
  crashes; ld_classic refuses it.  The survey had tried only a variable in the same image.)
- ELF: a symbol a TLS operator names is STT_TLS (elfTlsRelocsOk for EM_X86_64), with aarch64's checks (defined in
  a thread-local section, not absolute).

Deliberate rejects (clang accepts them, assembling something else or nothing a link can use):
- A slot or descriptor operator (`@GOTTPOFF`, `@TLSGD`, `@TLSLD`, `@tlsdesc`) anywhere but `[rip + sym@OP]`:
  `[rbx + x@TLSGD]`, `fs:[x@GOTTPOFF]`, `offset x@GOTTPOFF`, `.uint32 x@TLSGD` (clang relocates them all); with an
  addend (clang drops `+ 4` after `@GOTTPOFF` on a mov and keeps it after `@TLSGD` — a slot plus an addend is
  nothing, the stage 2 precedent); with a segment override (the load would read fs.base plus the slot's address).
- `@TPOFF` / `@DTPOFF` in `[rip + …]` (clang: the absolute relocation with addend -4).
- A subtracted TLS symbol: `[rax - x@TPOFF]`, `[rip - x@GOTTPOFF]` (clang adds it).
- `@tlscall` anywhere but `call qword ptr [r64 + sym@tlscall]` (no index, segment, displacement or addend): clang
  takes it on mov / lea / jmp / rip, with an addend, as `call x@tlscall` and in `.uint64`.
- A TLS operator in a 1- or 2-byte datum (clang relocates `.uint16 x@TPOFF` with TPOFF32) or in a difference
  (clang drops the `- .` of `.uint32 x@TPOFF - .`).
- `@TLVP` anywhere but `mov r64, qword ptr [rip + _x@TLVP]` with no addend or segment override (`lea` included); every ELF operator on Mach-O (clang: "unsupported symbol modifier in relocation") and `@TLVP`
  on ELF.
- A numeric local label (`1b@TPOFF`; clang: "unknown token in expression").

## Stage 3d design: symbols in immediates and the other memory spellings (surveyed 2026-11-10, clang 22)

Commits: (3d1) a symbol as an immediate, `offset sym` (and `@TPOFF` / `@DTPOFF`), with `movabs`; (3d2) a symbol as
a memory operand's absolute displacement (`[x]`, `[rbx + x]`, a bare `x`) and the `disp[base]` spelling (`8[rbx]`,
`x@TPOFF[rax]`, `x@gottpoff[rip]`, `x[rip]`).  Both build the plain-symbol forms with the thread-local ones; the
rest of the x64 parser coverage follows.

3d1, what clang takes on ELF: `offset sym [± n]` as an instruction's immediate, always the full-width field (never
an imm8 short form) — R_X86_64_32S in a 64-bit operation's sign-extended imm32 (`mov rax`, the ALU group, `test`,
`push`, `imul r64, r/m, imm`, `mov qword ptr [m]`), R_X86_64_32 / 16 / 8 in a 32- / 16- / 8-bit one, R_X86_64_64 in
`movabs r64, offset sym` (REX.W B8+r io); `offset sym@TPOFF` / `@DTPOFF` in the imm32 of a 32- or 64-bit operation
(TPOFF32 / DTPOFF32) and in `movabs` (TPOFF64 / DTPOFF64).  On Mach-O, UNSIGNED of the field's size (`mov eax`,
`movabs`, `mov ax`); the sign-extended imm32 is an error (clang: "32-bit absolute addressing is not supported in
64-bit mode").  Library: an OP_IMM with a symbol (x64.ImmSym), its field relocated by the absolute data kinds
(asm.FIX_DATA_ABS8 / 16 / 32 / 64) or, for the sign-extended imm32, a new x64.FIX_ABS32S (ELF R_X86_64_32S; the
Mach-O writer's error); x64.MovAbs.  Deliberate rejects (clang takes them): a slot or descriptor operator or `@PLT`
as an immediate (`offset x@GOTTPOFF` is R_X86_64_GOTTPOFF on an imm32); `@TPOFF` / `@DTPOFF` in an 8- or 16-bit
field (clang relocates `mov ax, offset x@TPOFF` with TPOFF32); a symbol as a shift count, an INT vector or RET's
stack release (R_X86_64_8 / 16 — no program means a symbol's address there).  clang errors on `offset` before a
number or `.`.  bnas emits `test eax, offset x` as F7 C0 where clang has A9 (no accumulator short forms yet).

3d2, what clang takes (surveyed again 2026-11-10 for the design): a memory operand is an optional displacement
written before any brackets — a symbol plus numbers (one expression, `x + 8`, `8 + x`, `N + x`, `(x)`), the symbol
optionally with an operator and an addend after it (`x@TPOFF + 8`) — then any number of bracket groups, all summed
(`8[rbx]`, `x[rbx + 8]`, `x + 8[rbx]`, `N[rbx]`, `x[8]`, `[rbx][rcx*4]`, `x[rbx][8]`, `[x][rbx]`); a group's terms
are today's plus one symbol term (`[x]`, `[x + 8]`, `[rbx + x]`, `[x + rcx*4]`, `[(x + 8)]`) and `rip` anywhere
(`x[rip]`, `x[rip + 8]`, `[x + rip]`, `[rip][x]`, `[x@GOTPCREL + rip]`).  With no bracket group the operand is
memory when it has a symbol (`mov rax, x`, `push x`, `lea rax, x`, `qword ptr x + 8`, `fs:x`, a bare `x@TPOFF`:
the absolute [disp32]) and otherwise an immediate as today (`N`, `N + 4`).  A plain symbol is R_X86_64_32S on the
forced disp32 (x64.MemSym with FIX_ABS32S; on Mach-O the writer's error, as clang's "32-bit absolute addressing is
not supported in 64-bit mode"); beside `rip` it is `[rip + x]` (PC32 / SIGNED); `@TPOFF` / `@DTPOFF` / `@tlscall` and
the RIP operators as today, wherever written (`x@TPOFF[rax]`, `fs:x@TPOFF[rbx]`, `x@gottpoff[rip]`,
`x@tlsgd[rip]`, `x@tlsdesc[rip]`, `x@GOTPCREL[rip]`, `call x@tlscall[rax]`).  JMP / CALL take memory in the
`disp[...]` spelling (`call x[rbx]`, `jmp 8[rbx]`, `call x[rip]`); a bare symbol plus numbers stays a direct
target.  Deliberate rejects (clang misreads them): a subtracted or negated symbol (`[rbx - x]`, `-x[rbx]`, `8 - x`:
clang adds x), a scaled symbol (`[x*2]`, `[rbx + x*1]`: clang drops the scale), `rip` beside a base or index
(`[rip + rbx]`, `x[rip][rbx]`: clang drops rip), a slot, descriptor or `@PLT` operator outside `[rip + ...]`
(`x@GOTPCREL`, `x@gottpoff[rbx]`, `x@PLT[rbx]`: relocated as nonsense), a number in another group beside a slot
(`x@GOTPCREL[rip][8]`: the addend rule), a register in the displacement before or without brackets (`x@TPOFF +
rbx`: clang drops it), and a size with a bare number (`qword ptr 8`: clang an immediate).  clang rejects `[rbx]8`,
`[rbx]+8`, `x[rbx]@TPOFF` and two symbols.  Left for x64 parser coverage: `movabs`'s moffs forms (`movabs rax, [x]`,
A1 with R_X86_64_64), and CALL / JMP through `[rip + x@GOTPCREL]` (GCC's `-fno-plt` call; clang GOTPCRELX /
X86_64_RELOC_GOT; the library takes no GOT operand there).

## Stage 4 design: the arm32 operators (surveyed 2026-12-07, Apple clang 21 armv7-linux-gnueabihf, GNU as
2.46 arm-linux-gnueabihf)

A suffix `(OP)` directly after a symbol's name, any case, a space allowed before it (`.word x (TPOFF)`),
read where `(PLT)` is read today (expr.bn's terminal, ExprResult), with the claude-todo.md entry "arm32:
the PIC operators" folded in (the same suffix):
- data words (`.uint32`): `(TPOFF)` R_ARM_TLS_LE32, `(GOTTPOFF)` TLS_IE32, `(TLSGD)` TLS_GD32, `(TLSLDM)`
  TLS_LDM32, `(TLSLDO)` TLS_LDO32, `(TLSDESC)` TLS_GOTDESC, `(GOT)` GOT32 (GOT_BREL), `(GOTOFF)` GOTOFF32,
  `(GOT_PREL)` GOT_PREL, `(TARGET1)`, `(TARGET2)`, `(SBREL)` SBREL32 -- both tools -- and clang's `(PREL31)`
  (GNU as: "unrecognized relocation suffix").  REL: the addend is the word in the field.
- A number after the operator is its addend (`x(TPOFF) + 4`), and so is a fixed difference, the PIC
  idiom's `x(GOTTPOFF) + (. - .L1 - 8)` (both tools write fffffffc at offset 4).  A subtracted location
  not fixed (`x(GOTTPOFF) - (.L1 + 8)`, `x(GOT_PREL) - .`) is read, after a PC-relative operator (IE32,
  GD32, LDM32, GOTDESC, GOT_PREL, PREL31), as `+ (. - N)`: clang's -4 for IE32 and GOT_PREL; clang
  rejects it for GD32 / LDM32 / GOTDESC ("invalid fixup for 4-byte pc-relative data relocation") and
  GNU as writes +4 there and for IE32 -- 8 off its own `+ (. - .L1 - 8)` -- so clang's reading is taken
  for all of them.  After any other operator a subtracted location is an error (clang's, for TLSLDO).
- branches: `bl x(TLSCALL)` / `blx x(TLSCALL)` R_ARM_TLS_CALL, the field 0 (eb000000 / fa000000, no -8
  baked), both tools; `bl x(PLT)` as today.
- `.tlsdescseq x`: R_ARM_TLS_DESCSEQ against x at the current location (GNU as; clang writes it against
  no symbol).
- a literal pool's `ldr r0, =x(TPOFF)`: clang's (TLS_LE32 on the entry; GNU as rejects it).
A thread-local operator's symbol is STT_TLS (elf_tls.bn, as on the other arches).  Kinds: arm32's
fixup kind for an operator is 400 + its relocation type.

## Stage 5 design: the template and local-exec (surveyed 2026-12-08, lld 21, GNU ld 2.42 / 2.46, clang 21)

- Layout: `.tdata` then `.tbss` open the writable group (GNU ld's order), the template's start aligned
  to the larger of their alignments; `.tbss` takes no room in the image (what follows starts at
  `.tdata`'s end) and no load segment holds it (lld's PT_LOAD covers `.tdata` only).  PT_TLS: R,
  p_vaddr the template's start, p_filesz `.tdata`'s, p_memsz not rounded up (lld 21), p_align the
  larger alignment; after the load segments (static) or PT_DYNAMIC (dynamic).
- Offsets from the thread pointer, lld's getTlsTpOffset (glibc's and musl's placement): x86-64
  (variant II) S - p_memsz - ((-p_vaddr - p_memsz) mod align); AArch64 / arm32 (variant I) S + tcb +
  ((p_vaddr - tcb) mod align), tcb 16 / 8; S the offset in the template.  Checked against lld 21 on
  clang's output for five `__thread` variables (x86-64 -0x60 .. -0x20; AArch64 and arm32 0x20 .. 0x60).
- Local-exec: x86-64 TPOFF32 (signed 32-bit, lld) and TPOFF64; arm32 TLS_LE32 (unchecked, lld);
  AArch64 move-wides as lld (signed, MOVZ / MOVN by sign -- GNU ld keeps a MOVZ), ADD hi12 (24 bits,
  both), lo12_nc and LDST*_NC (lld, the load / store's alignment checked), and the checked lo12 forms
  GNU ld's way ([0, 4096), aligned) -- lld 21 reports them as "unknown relocation" -- with
  LDST128_TPREL_LO12, which GNU ld 2.46 does not link either, by the same rule.
- A thread-local relocation of a symbol that is not thread-local, the reverse, or one of a weak
  reference nothing defines, is an error: GNU ld rejects the mix when it binds the reference ("TLS
  reference in a.o mismatches non-TLS definition"); lld 21 links all of them, writing an address as an
  offset or the reverse.  Every definition in a TLS section is thread-local, whatever its type; STT_TLS
  defined outside one is rejected, and so is a TLS common (`.tls_common`, which neither clang nor GCC
  13 writes).
- Dynamic links: a thread-local reference to a library's symbol is an error (local-exec never reaches
  it; initial-exec is stage 6); an exported thread-local definition is STT_TLS, its value its offset in
  the template.
- Scripted layouts reject thread-local inputs until stage 8.  bnld's command line has no arm32 Linux
  target, so arm32's local-exec is covered by unit tests; the e2e (e2e/bnld-tls-linux.sh) runs x86-64
  and aarch64, static (a freestanding runtime that sets the thread pointer up from PT_TLS through
  AT_PHDR) and dynamic (glibc's ld.so).

## Stage 6 design: initial-exec (surveyed 2026-12-08, lld 21, GNU ld 2.46 x86-64 / aarch64, 2.42 arm32)

- 6a, a symbol the program defines (static links, and a dynamic link's own thread-local storage): the
  load of the GOT slot is rewritten into local-exec where lld or GNU ld rewrites it; otherwise the
  reference reaches a linker-made slot holding the offset from the thread pointer (GotSlot.Tls, after
  the address slots, filled by fillGotSlots).
  - x86-64, GNU ld 2.46's bytes (lld 21's where it has the form): GOTTPOFF MOV becomes MOV imm32 (C7
    /0), ADD a LEA, or ADD imm32 (81 /0) for RSP and R12; CODE_4 (REX2) MOV / ADD become MOV / ADD
    imm32, R3 / R4 moved to B3 / B4; CODE_5 (MOVRS, REX) becomes `2e 2e REX C7`; CODE_6 (EVEX map 4)
    ADD into a register (03, or 01 with ND) becomes ADD imm32 (81 /0), R moved to B, and EVEX MOVRS
    `2e 2e d5 REX2 C7`.  lld 21 lacks CODE_5, the plain `{evex}` ADD and EVEX MOVRS, and its CODE_6 ADD
    rewrite loses R3 when R4 is set: `addq x@gottpoff(%rip), %r28, %r9` becomes an ADD of R20.  Errors,
    as both linkers make them: another instruction (an XOR, a CMP, a 32-bit MOV -- bnas, like clang,
    takes @GOTTPOFF on any); an EVEX ADD into memory (01 without ND: GNU ld rewrites it into an ADD into
    the register, lld rejects it); an addend other than the field's -4 (lld writes the offset + A + 4,
    GNU ld the offset).  Checked by a review against GNU ld 2.46 on 944 GNU-as-assembled instances
    (every register, NDD pairs in both orders, NF).
  - AArch64: ADRP / LDR become MOVZ (bits 31:16, LSL 16) / MOVK (bits 15:0), each to its own register
    (both linkers), the offset in [0, 2^32) (lld's check).  LD_GOTTPREL_PREL19 and MOVW_GOTTPREL_G1 /
    G0_NC -- lld 21 "unknown relocation", GNU ld through a slot -- reach a slot; the move-wide gets the
    slot's offset from the GOT's start, MOVZ / MOVN by sign, where GNU ld keeps the object's MOVN
    (clang and bnas write MOVN for `movz x, :gottprel_g1:`) and so computes a wrong value.  clang's
    tiny code model writes the literal load (the e2e's tiny builds).
  - arm32 TLS_IE32: a slot (neither linker rewrites it), the word slot + A - P.
- 6b, a shared library's symbol (surveyed 2026-12-10, lld 21, GNU ld 2.46 x86-64 / aarch64): the
  slot is filled by a dynamic relocation (R_X86_64_TPOFF64 / R_AARCH64_TLS_TPREL64, addend 0) against
  an STT_TLS import, and the instruction keeps its load of the slot (both linkers, whatever the
  instruction: an XOR too).  Decided by the rules above, so no question:
  - A library's definition decides whether a name is thread-local (the first in DT_NEEDED order); a
    mismatch either way is an error, as GNU ld makes it ("TLS reference in a.o mismatches non-TLS
    definition in lib.so section .data", "TLS definition in lib.so section .tdata mismatches non-TLS
    reference in a.o", for a GOT load or a call) -- lld 21 links an initial-exec load of a data
    symbol through a GLOB_DAT slot, and a GOT load or a call of a thread-local one through a TPREL64
    slot or a JUMP_SLOT.
  - A thread-local reference to a name no needed library defines is an error, weak or not (stage
    5's rule: lld writes a TPOFF64 / TPREL64 against the weak UND symbol, GNU ld x86-64 rewrites
    the load into `mov $0` and aarch64 writes the TPREL64).
  - x86-64: the field is the slot + A - P (G + GOT + A - P), as both linkers write it and as bnld
    writes a GOTPCREL of an import -- A is the field's distance back from the instruction's end,
    -5 for a CMP with an imm8 after it (review 2026-12-10: the -4 rule first written here
    rejected that; only the program's own variables need -4, to be rewritten).
    AArch64: a slot per (symbol, addend),
    its TPREL64 carrying the addend -- AAELF64's G(GTPREL(S+A)), the GOT's rule here (GNU ld drops
    the addend, lld reads past the slot).  The literal and move-wide forms reach the slot as for the
    program's own (lld 21: "unknown relocation"; GNU ld keeps the object's MOVN).
  - arm32 (R_ARM_TLS_TPOFF32) waits for a dynamic arm32 link.

## Stage 7 design: general / local-dynamic and TLSDESC in an executable (surveyed 2026-12-10, lld 21, GNU ld 2.46, clang 21)

bnld writes only executables, so every general-dynamic, local-dynamic and TLSDESC sequence is rewritten:
into local-exec for the program's own symbol, into initial-exec (the import's slot, stage 6b) for a shared
library's.  Staged 7a x86-64 (7a1 general- and local-dynamic through __tls_get_addr, 7a2 TLSDESC), 7b
AArch64, 7c arm32.

- 7a, x86-64 -- lld and GNU ld write the same bytes (clang's -fpic output, -fno-plt, -mcmodel=large,
  -mtls-dialect=gnu2), except where noted:
  - General-dynamic: `66 48 8d 3d` lea rdi, [rip + x@tlsgd] then `66 66 48 e8` call __tls_get_addr@PLT
    (PLT32 or PC32), or `66 48 ff 15` call [rip + __tls_get_addr@GOTPCREL] (GOTPCRELX, -fno-plt): the 16
    bytes become `64 48 8b 04 25 00 00 00 00` mov rax, fs:0, then `48 8d 80` lea rax, [rax + tpoff(x)]
    (own) or `48 03 05` add rax, [rip + slot] (a library's).  GCC's large-model form (lea rdi without
    the 66; `48 b8` movabs rax, __tls_get_addr@PLTOFF; `48 01 d8` add rax, rbx; `ff d0` call rax, 22
    bytes) is GNU ld's: mov rax, fs:0; lea; `66 0f 1f 44 00 00` -- lld 21 writes `48 8b 04 25` (no fs)
    and leaves stray bytes.  For a library's x the same: GNU ld's mov rax, fs:0; add rax, [rip + slot];
    nopw -- lld writes the same broken bytes and a TPOFF64 with a garbage addend (0x6400000000000000).
  - Local-dynamic: `48 8d 3d` lea rdi, [rip + x@tlsld] then `e8` call (12 bytes) or `ff 15` call [rip]
    (13): `66 66 66` (or four 66) `64 48 8b 04 25 00 00 00 00` mov rax, fs:0; and every DTPOFF32 /
    DTPOFF64 in an allocated section is the offset from the thread pointer (tpoff(x) + A) -- in a
    register (`mov r14, x@dtpoff`, the large model) as in a displacement -- and in a data word (`.quad
    x@dtpoff` in .data), as lld writes it: GNU ld keeps the offset in the module there (it converts only
    in code sections), which code adding it to the rewritten sequence's rax (the thread pointer) misreads.
    The large-model local-dynamic form (lea rdi, x@tlsld; movabs rax, __tls_get_addr@PLTOFF; add rax, rbx;
    call rax, 22 bytes) is GNU ld's: `66 66 66 66 2e 0f 1f 84 00 00 00 00 00` nopw, then mov rax, fs:0; lld
    rejects it ("expected R_X86_64_PLT32 or R_X86_64_GOTPCRELX after R_X86_64_TLSLD").  (Corrected after the
    7a1 review: GNU ld 2.46's assertion, elf64-x86-64.c:5070, is on a DTPOFF64 in code -- `movabs rdx,
    x@dtpoff` -- which lld writes as the offset from the thread pointer, as bnld does.)  Both large-model
    forms take GNU ld's add rax, rbx or r15 only.  A TLSGD addend other than the field's -4 is an error (lld
    adds it to the offset or to the slot's address, GNU ld drops it), as initial-exec's is.
  - The call's relocation is dropped, and __tls_get_addr needs no definition and is no import (both
    linkers: a static link with nothing defining it links).
  - TLSDESC: GOTPC32_TLSDESC on `lea r, [rip + x@tlsdesc]` (REX 48 / 4c, or REX2 d5 with
    CODE_4_GOTPC32_TLSDESC), into any register: own -- `mov r, imm32` (c7 /0, R moved to B: `48 c7 c1`
    for rcx, `d5 18 c7 c0` for r16); a library's -- `mov r, [rip + slot]` (8b, the lea's REX kept).
    TLSDESC_CALL on `ff 10` call [rax] becomes `66 90`; a call through another register is an error, as
    GNU ld makes it ("must be used in indirect CALL with RAX register only"; lld relaxes it, though the
    descriptor's convention is RAX's).  _TLS_MODULE_BASE_ (clang's local-dynamic with gnu2) is 0, its
    DTPOFF32s the offsets from the thread pointer, so fs:[rax + DTPOFF] still reaches the variable.
    7a2 as landed: _TLS_MODULE_BASE_ is bnld's when neither an object nor a layout defines it (a
    thread-local symbol at the thread pointer under every model, no import, never undefined; x86-64 only
    until 7b's probe); an object's own is an ordinary symbol, as in lld.  A REX2 lea into rax .. r15 is
    rewritten (GNU ld; lld rejects it); a REX2 without W or with M0 is an error (lld; GNU ld writes a
    32-bit mov or broken bytes); a lea addend other than -4 and any call addend are errors.  A stray B
    bit in a REX2 or EVEX prefix is dropped -- the RIP-relative operand ignores it, and once R moves to
    B it names another register (lld and GNU ld keep it in a REX2, lld in an EVEX) -- in initial-exec's
    rewrite too; a stray X is kept, as both keep it.  A rewrite sees only its field's input section: an
    instruction cut across two is an error, as GNU ld makes it (lld rewrites the other section's bytes).
  - Anything else after a TLSGD / TLSLD (no call, another register, missing prefixes) is an error (GNU
    ld: "TLS transition from R_X86_64_TLSGD to R_X86_64_GOTTPOFF ... failed").
- 7b, AArch64 -- clang writes TLSDESC for general- and local-dynamic alike (no -mtls-dialect; a static
  variable by its own symbol, not _TLS_MODULE_BASE_): ADRP (TLSDESC_ADR_PAGE21) / LDR (TLSDESC_LD64_LO12) /
  ADD (TLSDESC_ADD_LO12) / BLR (TLSDESC_CALL) become, own, `movz x0, #hi, lsl 16` / `movk x0, #lo` / nop /
  nop; a library's, `adrp x0, slot` / `ldr x0, [x0, slot lo12]` / nop / nop (lld and GNU ld alike).
  7b1 as landed: the offset plus the addend outside [0, 2^32) is an error at each of the four
  relocations, as lld makes it (GNU ld keeps the low 32 bits); an import's addend reaches a (symbol,
  addend) GOT slot of its own, as initial-exec's does (lld loads the word A bytes past the import's
  slot, GNU ld drops A); each relocation must sit on the instruction its kind names (ADRP, a 64-bit LDR,
  a 64-bit unshifted ADD into x0, BLR), where both linkers overwrite whatever is there.
  Probed 2026-12-11 -- lld 21 links none of these on AArch64 ("unknown relocation"), GNU ld 2.46 all:
  - The tiny model (GNU as's; GCC 16's -mcmodel=tiny writes the small model's sequences): `ldr x1,
    :tlsdesc:x` (TLSDESC_LD_PREL19) / `adr x0, :tlsdesc:x`
    (TLSDESC_ADR_PREL21) / blr: own, `movz x0, #hi, lsl 16` / `movk x0, #lo` / nop; a library's, `ldr
    x0, slot` (literal) / nop / nop.
  - The large model's TLSDESC_OFF_G1 / OFF_G0_NC / LDR / ADD (GNU as's :tlsdesc_off_g1: ..; no compiler
    writes them; clang takes -mcmodel=large only with -fno-pic).  GNU ld's bytes to record in 7b3.
  - Traditional general-dynamic (GCC -mtls-dialect=trad): `adrp x0, :tlsgd:x` / `add x0, x0,
    :tlsgd_lo12:x` / `bl __tls_get_addr` / nop: own, `movz x0, #hi, lsl 16` / `movk x0, #lo` / `mrs x1,
    tpidr_el0` / `add x0, x1, x0`; a library's, `adrp x0, slot` / `ldr x0, [x0, slot lo12]` / mrs /
    add.  Tiny (`adr x0, :tlsgd:x` / bl / nop): own, `mrs x1, tpidr_el0` / `add x0, x1, #hi, lsl 12` /
    `add x0, x0, #lo`.  The MOVW forms (:tlsgd_g1: / :tlsgd_g0_nc:) to probe in 7b3.
  - Local-dynamic (GNU as's :tlsldm: / :tlsldm_lo12_nc:, then bl): `mrs x0, tpidr_el0` / `add x0, x0,
    #16` (the TLS block's start) / nop / nop, and the DTPREL relocations in code (TLSLD_ADD_DTPREL_HI12 /
    LO12_NC, TLSLD_LDST*_DTPREL_LO12) the offsets in the block.
  - _TLS_MODULE_BASE_ through a descriptor: GNU ld's is the block's start (16 past the thread pointer),
    the DTPREL offsets from it module-relative; lld leaves it undefined.  bnld's (7a2's: at the thread
    pointer) takes GNU's place on AArch64.
  - A DTPREL64 data word: both reject it (GNU ld: "dangerous relocation: unsupported relocation").
  - A descriptor sequence with no TLSDESC_CALL: both link it, leaving the code's own blr through a
    register nothing loaded (x86-64 alike).  bnld rejects, when reading an object, a symbol whose
    descriptor relocations cannot all belong to whole sequences: on AArch64 unless the four kinds
    are equally many (clang and GCC write them as one unit), on x86-64 leas with no call or calls
    with no lea (GCC 16 -Os hoists one lea into r12 for several calls, so not equal counts); a
    symbol with a descriptor kind bnld does not link (tiny, large, PAuth; x86-64 CODE_5 / CODE_6)
    is left to the link's error naming that kind.  Landed binate `8870a1011`.
  Next: 7b2, bnas's GNU-as operators for these (:tlsgd:, :tlsgd_lo12:, :tlsgd_g1: / :tlsgd_g0_nc:,
  :tlsldm:, :tlsldm_lo12_nc:, :tlsdesc_off_g1: / :tlsdesc_off_g0_nc:, the tiny `ldr Rt, :tlsdesc:` /
  `adr :tlsdesc:`), which clang lacks (and mis-encodes the tiny ldr); 7b3, bnld's links of them with
  GNU ld's bytes.
- 7c, arm32 -- neither linker rewrites general- or local-dynamic code (clang writes general-dynamic
  only: a TLS_GD32 literal, `add r0, pc, r0`, `bl __tls_get_addr`; GCC local-dynamic for its own
  statics: a TLS_LDM32 literal, then each TLS_LDO32): the call stays, so the program defines
  __tls_get_addr (a static link's runtime), and the linker fills the GOT pair for the program's own
  symbol (probed 2026-12-15, lld 21 and GNU ld 2.46 alike): module 1, then its offset in the template;
  TLS_LDM32's one pair module 1, offset 0; TLS_LDO32 the offset in the template.  A library's pair
  (DTPMOD32 / DTPOFF32 against it) waits for a dynamic arm32 link.
- 7c1 as landed (binate `5dff9a940`): the above, a pool word the pair + A - P; the pairs GotSlots
  marked by their word (Dtv); a relocation in a section the reader dropped asks for no pair or slot
  (the review's; collectDynGotSlots' address slots, gotBaseRelocated and classifyImports likewise in
  binate `a43a84a01`).
- 7c2, arm32's TLS descriptors: GCC's -mtls-dialect=gnu2 (a TLS_GOTDESC literal, `bl x(tlscall)`:
  TLS_CALL / THM_TLS_CALL) and GNU as's `.tlsdescseq` form (`add rx, pc, ry` / `ldr rx, [ry, #4]` /
  `blx rx`, each TLS_DESCSEQ / THM_TLS_DESCSEQ).  lld 21 rejects them; GNU ld 2.46 rewrites them by the
  symbol's binding (probed 2026-12-15): a local one into local-exec (the literal its TP offset; the
  call a nop -- Arm `mov r0, r0`, Thumb-2 `nop.w`, Thumb-1 bf00 bf00; the sequence's ADD `mov rx, ry`
  (Thumb `mov r8, r8`), its LDR and BLX nops), a global one into initial-exec even when the program
  defines it (the literal slot + (A - 8, or A - 5 for Thumb) - P; the call `ldr r0, [pc, r0]`, Thumb
  `add r0, pc` / `ldr r0, [r0]`; the ADD kept, `ldr rx, [ry, #4]` `ldr rx, [ry]`, `blx rx` `mov r0,
  rx`); a `.tlsdescseq` on any other instruction, a 32-bit Thumb one included, an error.  Decided
  (user, 2026-12-15: "continue with 7c2 (where you can go with your recs)"): local-exec for every
  symbol the program defines, as bnld's x86-64 and AArch64 descriptors (GNU ld's local form); on a
  Thumb-1 target the local call becomes `mov r8, r8` twice (46c0 46c0), where GNU ld's bf00 is
  undefined before ARMv6T2, and `nop.w` otherwise.  As planned (called out to the user 2026-12-15):
  GNU ld's bytes (its using_thumb2: nop.w, else bf00 bf00) but where bf00 is undefined (Tag_CPU_arch
  v4T .. v6KZ or v6K, or no attributes), which gets 46c0 46c0; and the sequence's ADD must write r0
  (Arm `add r0, pc, ry`, Thumb `add r0, pc`), which GNU ld does not check.
- 7c2 as landed (binate `571c471e2`): the above, and from its review: GNU ld checks an open-coded
  call's instructions but overwrites a call whatever it is, where bnld requires a BL or BLX; the
  sequence check counts an open-coded call's ADD, LDR and BLX apart (each read from its
  instruction), and asks for pool words exactly when there are calls; an instruction of another
  shape is left to the link's error.  GCC 15's gnu2 output (Thumb-2 -O2, Arm -Os) was linked and run
  by hand, as the e2e's host has no arm32 GCC; the e2e runs bnas Arm and clang-assembled Thumb
  sequences.

## Stage 7b2 design: bnas's GNU-as AArch64 TLS operators (probed 2026-12-11, GNU as 2.46, clang 21)

clang 21 has none of these but the tiny model's `ldr Rt, :tlsdesc:sym`, which it writes with the
generic LD_PREL_LO19 (a mis-encoding), so bnas follows GNU as, rejecting what GNU as rejects, with
two rules of bnas's own that already cover the existing operators: no addend on a GOT-slot or
descriptor reference (GNU as takes one; user 2026-10-14, plan-aa64-asm-symbols.md 3d (2a): keep
rejecting GOT addends), and a marker directive checks the instruction it marks, as `.tlsdesccall`
does (GNU as marks anything).  New isa kinds, numbered as the others (R_AARCH64_<name> = kind + 312):
200 .. 204 TLSGD, 205 .. 207 TLSLD, 248 / 249 TLSDESC_LD_PREL19 / ADR_PREL21, 253 .. 256
TLSDESC_OFF_G1 .. TLSDESC_ADD.  Any case, as the others.  Mach-O has none.
- General-dynamic: `adrp Xd, :tlsgd:sym` (TLSGD_ADR_PAGE21), `adr Xd, :tlsgd:sym` (TLSGD_ADR_PREL21;
  W rejected), `add Rd, Rn, :tlsgd_lo12:sym` (TLSGD_ADD_LO12_NC: W or X, SP allowed, `lsl #12` taken,
  as GNU as takes them; SUB, ADDS and a load / store rejected), `movz` / `movn Rd, :tlsgd_g1:sym`
  (TLSGD_MOVW_G1; MOVK rejected, as GNU as rejects it) and `movz` / `movn` / `movk Rd,
  :tlsgd_g0_nc:sym` (TLSGD_MOVW_G0_NC), W or X, the written opcode kept (clang's MOVZ-to-MOVN is
  for its own checked kinds; GNU as writes what it is given).
- Local-dynamic: `adrp` / `adr Xd, :tlsldm:sym` (TLSLD_ADR_PAGE21 / PREL21) and `add Rd, Rn,
  :tlsldm_lo12_nc:sym` (TLSLD_ADD_LO12_NC), as `:tlsgd_lo12:`.  Neither assembler has syntax for
  TLSLD_MOVW_G1 / G0_NC or TLSLD_LD_PREL19 (`:tlsldm_g1:`, `ldr Rt, :tlsldm:sym` rejected), so
  bnas has none.
- The tiny model's descriptor: `ldr Rt, :tlsdesc:sym` (TLSDESC_LD_PREL19; any literal load, PRFM
  and LDRSW too, as `:gottprel:`'s and GNU as) and `adr Xd, :tlsdesc:sym` (TLSDESC_ADR_PREL21).
- The large model's: `movz` / `movn` / `movk Rd, :tlsdesc_off_g1:sym` (TLSDESC_OFF_G1, MOVK too, as
  GNU as takes it) and `:tlsdesc_off_g0_nc:` (TLSDESC_OFF_G0_NC), W or X; `.tlsdescldr sym` and
  `.tlsdescadd sym` mark the next instruction (TLSDESC_LDR / TLSDESC_ADD), which must be an `ldr` /
  an `add`, as `.tlsdesccall`'s a call; one symbol name, as `.tlsdesccall` (GNU as also takes an
  addend, and silently drops a number's relocation).
- `mov` with any of the new MOVW operators is an error, as in GNU as ("bad expression"); an
  explicit `lsl` beside one is too, as beside the others.
- 7b2 as landed (binate `3bd84f131`): as designed.  The markers refuse a constant's name, as
  `.tlsdesccall` does, and an alias with an addend is refused where a new operator uses it.  GCC 16
  writes only `:tlsgd:` / `:tlsgd_lo12:` of these (-mtls-dialect=trad); the rest are hand-written GNU as.

## Stage 7b3 design: bnld's links of AArch64's GNU-ld-only TLS forms (probed 2026-12-11, GNU ld 2.46)

lld 21 links none of these ("unknown relocation"); bnld follows GNU ld's bytes (probes: the 7b section
above, and p7b3), with its own shape checks as in 7b1 (each relocation on the instruction its kind
names) and a call of __tls_get_addr checked the way x86-64's is (x64TlsCalls: the call's relocation
dropped, __tls_get_addr then no definition).  TCB = 16: the TLS block starts 16 past the thread pointer.
- 7b3a, local-dynamic.  `adrp x0, :tlsldm:x` / `add x0, x0, :tlsldm_lo12_nc:x` / `bl __tls_get_addr` /
  nop becomes `mrs x0, tpidr_el0` / `add x0, x0, #start` / nop / nop; the tiny `adr x0, :tlsldm:x` / bl /
  nop the same mrs / add / nop -- x0 the block's start.  Every DTPREL relocation in code (TLSLD_MOVW_DTPREL
  G2 .. G0_NC, TLSLD_ADD_DTPREL HI12 / LO12 / LO12_NC, TLSLD_LDST8..128_DTPREL_LO12 / _NC) is the
  variable's offset in the block (GNU ld writes a checked MOVW chunk's MOVZ as MOVZ: the offset is never
  negative), with the range and alignment checks of the TPREL ones.  _TLS_MODULE_BASE_ on AArch64 is the
  block's start (a descriptor against it gives 16; GNU ld's model, lld has none), not 7a2's thread pointer.
  Errors: a TLSLD or DTPREL against a shared library's symbol (GNU ld: undefined __tls_get_addr,
  "unresolvable"), a TLSLD sequence whose call is missing (GNU ld 2.46 aborts on an assertion) or is not of
  __tls_get_addr (GNU ld rewrites it anyway).
- 7b3a as landed (binate `90296cf76`): start is the block's aligned start (16 rounded up to the block's
  alignment, as bnld's other TLS offsets have it); GNU ld 2.46 adds 16 whatever the alignment, which past
  16 misses the block, so bnld differs there.  Also errors: an ADRP without its ADD or the reverse, a tiny
  ADR not into x0, an addend on a sequence, a block starting past the rewritten ADD's 12 bits, and (as in
  GNU ld) a negative offset in a checked MOVW DTPREL chunk and _TLS_MODULE_BASE_ with no thread-local
  storage.
- 7b3b, general-dynamic.  Own x: `adrp x0, :tlsgd:x` / `add x0, x0, :tlsgd_lo12:x` / bl / nop becomes
  `movz x0, #hi, lsl 16` / `movk x0, #lo` / `mrs x1, tpidr_el0` / `add x0, x1, x0`; the tiny `adr x0,
  :tlsgd:x` / bl / nop `mrs x1, tpidr_el0` / `add x0, x1, #hi12, lsl 12` / `add x0, x0, #lo12` (the offset
  under 2^24); the MOVW `movz x0, :tlsgd_g1:x` / `movk x0, :tlsgd_g0_nc:x` / `add x0, x0, x1` (the GOT
  base) / bl / nop `movz x0, #g2, lsl 32` / `movk x0, #g1, lsl 16` / `movk x0, #g0` / mrs x1 / add.  A
  library's x: the small form `adrp x0, slot` / `ldr x0, [x0, slot lo12]` / mrs / add, the tiny `ldr x0,
  slot` (literal) / mrs / add, through 6b's slot (an addend: a (sym, A) slot, as 7b1).  The MOVW form against
  a library's x: GNU ld writes `ldr x0, <itself>` (a literal load of offset 0) -- broken, lld has none:
  an error (user, 2026-12-13: "let's reject").  The ADRP must write x0, as the ADD must be 64-bit into x0:
  for a library's x GNU ld keeps another ADRP register and loads through x0, which nothing set, and for
  the program's own x it writes x0 in the ADRP's place, clobbering x0 for code between the two -- an
  error (user, 2026-12-14: "Reject non-x0 ADRP (Recommended)"; GNU ld ignores the register for own x
  only, which the probes first read as for both).
- 7b3b as landed (binate `46beaa2d5`): the design above.  Also errors: an ADRP without its ADD, a MOVZ
  without its MOVK, or the reverse (GNU ld rewrites either alone); an instruction other than its kind
  names (a 64-bit unshifted ADD immediate into x0, an ADR into x0, a 64-bit MOVZ or MOVK, the MOVW form's
  MOVK followed by a 64-bit unshifted register ADD into x0); a call not followed by a nop, which the
  rewrite overwrites (GNU ld overwrites whatever is there); and an own offset past the rewrite's range
  (2^32, 2^24 tiny, 2^48 MOVW) or negative.  A library's x with an addend takes a (sym, A) slot, where GNU
  ld drops the addend.  The ADD must also read x0 (`add x0, x0, ...`), in the local-dynamic sequences as
  well (user, 2026-12-15: "do the x0 follow-up and 7b3c as a batch") — landed binate `8f7c9d224`,
  with bnld's own extension of the same rule, put to the user before landing (2026-12-15: "wait 7
  minutes, then land"): the local-dynamic ADRP into x0 (GNU ld writes `mrs x0` in its place, whatever its
  register: px0); the MOVW form's MOVZ and MOVK into x0 (GNU ld writes x0 in the MOVZ's place:
  p_gdmovwx2), the MOVZ shifted 16 and the MOVK unshifted; and its ADD of x0 and a register other than x0
  and xzr, in either order.
- 7b3c, the tiny and large models' descriptors.  Tiny `ldr Xt, :tlsdesc:x` (LD_PREL19) / `adr Xd,
  :tlsdesc:x` (ADR_PREL21) / blr: own movz x0 / movk x0 / nop (registers ignored, as GNU ld); a library's
  `ldr x0, slot` / nop / nop.  Large `movz x1, :tlsdesc_off_g1:x` / `movk x1, :tlsdesc_off_g0_nc:x` /
  `ldr x2, [x0, x1]` (TLSDESC_LDR) / `add x0, x0, x1` (TLSDESC_ADD) / blr: own `movz x0, #g2, lsl 32` /
  `movk x0, #g1, lsl 16` / `movk x0, #g0` / nop / nop; a library's `movz x1, #(slot - GOT)[31:16], lsl 16`
  / `movk x1, #[15:0]` / `ldr x0, [x0, x1]` (x0 the GOT's address, as the large model has it) / nop /
  nop.  tlsDescSequences counts each model's parts (tiny: LDR, ADR, call; large: the five), and its
  "unlinked" set (isUnlinkedTlsDescReloc) drops them.  GNU ld takes a 32-bit literal LDR (`ldr w1,
  :tlsdesc:x`); bnld's shape check asks for the 64-bit one, as 7b1's for LD64_LO12.
- 7b3c as landed (binate `03e624646`): the design above, except that a library's large-model MOVZ and
  MOVK keep their registers and its LDR becomes `ldr x0, [Xn, Xm]` through its own registers, as GNU ld
  writes them; with an addend a library's x takes a (sym, A) slot, as the small model's (GNU ld drops the
  addend).  GNU ld rewrites the tiny model as a unit at the LDR (the words 4 and 8 bytes past it, whatever
  is there: with the ADR first it crashes, with a gap its output is broken), so the tiny sequence must be
  its LDR, then its ADR and its call right after, of the same symbol in the same section
  (a64TlsDescTinyLayout); a review found an ADR before its LDR linked to wrong code.  Shapes, else an
  error: a 64-bit literal LDR, an ADR into x0, a 64-bit MOVZ shifted 16, an unshifted 64-bit MOVK, a
  64-bit register LDR, a 64-bit unshifted register ADD into x0; an own offset in [0, 2^32) tiny, [0,
  2^48) large.  The BLR becomes a nop with no range check (its model is not known there).  Only PAuth's
  descriptor kinds stay unlinked.  Open (asked 2026-12-15): whether 7b1's small-model ADRP and ADD must go
  through x0 too (both linkers write x0 at the ADRP; lld takes any register).

## Stage 8 design: scripted layouts (surveyed 2026-12-19, lld 21, GNU ld 2.46 aarch64 / x86-64, 2.45.50 arm-none-eabi, clang 21)

- Placement: `.tdata` and `.tbss` are output sections with SF_TLS (BeginSection's flags, a SectionSpec's Flags),
  placed as a GNU ld script writes them (`.tdata : { *(.tdata .tdata.*) }`, `.tbss : { *(.tbss .tbss.*) }`); no
  TLS-specific call or script item (user 2026-12-19: "ALIGNOF only (Recommended)").  A new AlignOf(sec) (ALIGNOF)
  gives an output section's alignment, for a runtime's alignment symbol; the template's other symbols are the
  driver's (SymbolAtDot, LoadAddrOf, DefineSymbol), as a script's are (picolibc's `__tls_base`, `__tls_align`, ...).
- A section with SF_TLS and no bytes (`.tbss`) takes no room: the location counter returns to where the section
  began (both linkers; a symbol defined in its body after its inputs is its end), and a region it is routed to
  keeps its cursor (GNU ld; user 2026-12-19: "No, as GNU ld (Recommended)" -- lld advances the region's cursor,
  though not the location counter).  A second such section after one starts at the first one's end (lld; GNU ld
  overlaps them, two variables at one offset).
- PT_TLS over the template when the program headers are derived: p_vaddr its start, p_paddr the LMA of that
  start (both linkers, for `.tdata : { ... } >ram AT>flash`), flags R.  The first thread-local section's start is
  not aligned up to the template's alignment (lld; GNU ld raises it): the offsets follow the template's start
  modulo its alignment either way.  Offsets as stage 5 (lld and GNU ld agree on these layouts; GNU ld writes the
  same ones with no PT_TLS).
- Explicit segments (user 2026-12-19: "Declared, as lld (Recommended)"): the driver declares DefineSegment(name,
  PT_TLS, flags) and assigns each thread-local section to it, besides `.tdata`'s PT_LOAD (a section may be in one
  PT_LOAD and the PT_TLS; `.tbss` needs no PT_LOAD).  Errors: thread-local storage and no PT_TLS (lld: "has an
  STT_TLS symbol but doesn't have a PT_TLS segment"; GNU ld links with none), a PT_TLS that leaves out a
  thread-local section or holds another section (both linkers then write a PT_TLS over part of the template),
  two PT_TLS.
- Rejected: an input placed in an output section whose SF_TLS differs from its own (lld: "incompatible section
  flags"; GNU ld makes the output section thread-local, `.data` with it); a section that is not thread-local
  between thread-local ones in layout order, among those not empty (GNU ld: "TLS sections are not adjacent";
  lld's PT_TLS covers it); a thread-local section with bytes after one without (lld's PT_TLS misses the `.tbss`,
  GNU ld overlaps them).
- drivers/staticelf.bn, which lays out what Link does, places `.tdata` and `.tbss` at the start of its writable
  group; e2e/bnld-tls-linux.sh's static programs link through it too, and arm32's through a driver of the e2e's.
- One commit, 8a and 8b together.  The review (2026-12-20) refined: with SectionAlign a `.tbss`'s
  start is aligned, and the location counter and its run region's cursor return to that aligned
  start (GNU ld; lld returns the location counter to before the alignment) -- the region
  decision's rule carried to the location counter; a stacked `.tbss` starts at the template's
  end aligned for it (lld); PT_TLS's p_offset is in the load segment holding every thread-local
  section with bytes, and a template no one segment holds so is rejected; a `.tbss` assigned to
  an explicit PT_LOAD takes no room in it (GNU ld; lld 21 counts it when it is the PT_LOAD's last
  section) but has its static base (lld's R_ARM_SBREL32); a thread-local relocation reaching a
  layout's symbol is rejected as reaching one that is not thread-local.
- Residual differences from lld (2026-12-20): lld treats thread-local sections as RELRO, so by
  default (-z relro) the section after the template starts a new PT_LOAD -- an R_ARM_SBREL32 in
  it measures from there, and an empty one has no static base -- where bnld's segments run on, as
  they do after a `.got`, which lld treats as RELRO too; a declared PT_TLS with no thread-local
  section is left out, where lld writes an empty one; and the builder starts every output section
  at the location counter, padding inside it, where both linkers align its start to its inputs'
  largest alignment (a symbol at a section's start can sit below lld's).

## Stage 9 design: Mach-O thread-local variables (surveyed 2026-12-21, ld64-1266.8, ld64.lld 22.1.5, Apple clang 21, arm64 macOS 26)

- What exists: bnld's one Mach-O link is arm64's dynamic one (LinkDynMacho; `-target macos-arm64
  -dynamic`, bnc's `--linker bnld` on arm64 Darwin).  Its reader rejects a thread-local section, and an
  x86-64 Mach-O object with relocations; bnld has no x86-64 Mach-O link (decision 1 below), and no static
  Mach-O link (macOS arm64 runs none; ld64 -static links descriptors when the program defines
  `__tlv_bootstrap`).
- clang's objects (C `__thread`, C++ `thread_local`): `__thread_data` (S_THREAD_LOCAL_REGULAR) and
  `__thread_bss` (S_THREAD_LOCAL_ZEROFILL, the `.tbss` directive) hold each variable's initial bytes,
  `_x$tlv$init` (not external); `__thread_vars` (S_THREAD_LOCAL_VARIABLES, alignment 1 in the object)
  holds the external `_x`, a 24-byte descriptor: an UNSIGNED naming `__tlv_bootstrap`, a zero key word,
  an UNSIGNED naming `_x$tlv$init`.  Code reaches it by ARM64_RELOC_TLVP_LOAD_PAGE21 / PAGEOFF12 on `adrp
  x0` / `ldr x0, [x0, #]` and calls through its first word; C++ adds a call to `__tlv_atexit`.  No
  compiler writes S_THREAD_LOCAL_VARIABLE_POINTERS or S_THREAD_LOCAL_INIT_FUNCTION_POINTERS, which stay
  rejected.
- Both linkers, with the same bytes on every probe that links: `__thread_vars` aligned to 8; the template
  `__thread_data` then `__thread_bss`, each section's alignment raised to the template's largest,
  `__thread_bss` taking room in __DATA right after `__thread_data`; a descriptor's third word its
  variable's offset from the template's start, not rebased; its first word bound to `__tlv_bootstrap` in
  libSystem; MH_HAS_TLV_DESCRIPTORS in the header; the ADRP taking the descriptor's page and `ldr xD, [xN,
  _x@TLVPPAGEOFF]` becoming `add xD, xN, #` the descriptor's page offset (the descriptor is in the image).
- Section order: lld places `__thread_vars` among __DATA's sections by input order, then the template last
  among the sections with bytes, `__thread_bss` first among the zero-fill ones; ld64 orders `__data` and
  `__thread_vars` otherwise for some inputs.  Layout merges into fixed kinds, so `__thread_vars` follows
  `.data` (lld's order when an object's `__data` comes first) -- a residual difference.
- Where the two differ, bnld rejects with lld, and follows ld64 where lld writes nonsense:
  - lld rejects, ld64 links: a TLVP relocation reaching a symbol outside `__thread_vars`, and any other
    reaching one in it (PAGE21 / PAGEOFF12, GOT_LOAD, BRANCH26, an UNSIGNED in `__data`) -- lld's
    "relocation requires that symbol _x (not) be thread-local".
  - lld writes nonsense: a descriptor's first word naming a symbol of the image (lld writes its address
    less the template's start; ld64 its address, rebased) -- bnld as ld64; a relocation on the key
    word (lld links it; ld64 fails an assertion) -- rejected.
  - A third word naming a symbol outside the template: lld writes its address less the template's
    start; ld64 does the same for one after the template and rejects one before it ("thread-locals
    too large") -- rejected, both (9b's review, 2026-12-22; the survey had ld64 rejecting both).
  - Both reject: TLVP_LOAD_PAGEOFF12 on an instruction that is not an LDR, and an addend (clang rejects
    `_x@TLVPPAGE+8`); bnld rejects an ADDEND entry before a TLVP one, as before a GOT_LOAD.
  - Both take `ldr w0, [x0, _x@TLVPPAGEOFF]` and write a 64-bit `add`: nonsense (the descriptor's
    pointer is 64 bits; bnas rejects the form), rejected.
  - Both take a reference to `_x$tlv$init` from ordinary code or data (the address of its initial
    bytes); so does bnld.
- Found by 9b's review (probed 2026-12-22, the same tools):
  - A `__thread_vars` an object aligns past 8 (hand-written; clang's ask 1): ld64 aligns it to 8; lld
    keeps the alignment and pads between two objects' descriptors, an image dyld refuses ("size (56)
    of thread-locals section __thread_vars is not a multiple of 24") -- bnld aligns it to 8, as ld64.
  - A TLVP load of a symbol inside a descriptor: ld64 warns ("fixed-size symbol '_mid' is located
    within another atom") and uses the descriptor's start; lld writes the symbol's address, so the
    code calls through the key word (SIGBUS) -- rejected, as is one past the last descriptor.
  - An addend on a descriptor's thunk or offset word: ld64 drops it; lld keeps it, and so does bnld.
  - Zero-size variables: both keep a zero-size `__thread_bss` at the template's end, a variable in it
    taking the template's end as its offset; so does bnld.
  - Binds: ld64 and lld list an import's bind sites in ascending address order (ADD_ADDR or the
    implicit +8 between them); bnld lists them in its relocations' order (descending for bnas's
    objects) -- the same binds, a different opcode stream.
  - `xcrun dyld_info -fixups` misreads, or crashes on, a classic bind stream with consecutive binds
    of one import -- ld64's and lld's as well as bnld's; dyld binds them right.  Read such an image
    with `dyld_info -opcodes`.
- A variable from a library (a TLVP reference to a name no input defines) needs a `__thread_ptrs` slot
  (S_THREAD_LOCAL_VARIABLE_POINTERS) bound to the library's descriptor.  bnld links only libSystem,
  which defines no thread-local variable (the SDK's libSystem.B.tbd lists none; ncurses' libraries do),
  so it rejects one, as the ELF link rejects a thread-local relocation to a name no needed library
  defines; both linkers report the name undefined.
- The descriptor's first word is an UNSIGNED in __DATA naming a libSystem symbol, which both linkers
  bind in place; bnld's Mach-O link binds only its `__got` slots and rejects such a word
  (classifyImports: "dynamic import reached by an unsupported (direct) relocation") -- decision 2.
- Commits: 9a, the binds; 9b, the template, the descriptors and the TLVP relocations, with unit tests
  and cases in e2e/bnld-macho-dynamic.sh (bnas's objects and clang's, a second thread seeing its own
  copies), run on this host.
- Decided 2026-12-21: (1) x86-64: stage 9 links arm64; X86_64_RELOC_TLV waits for an x86-64 Mach-O
  link, a todo entry of its own (user: "arm64 now, x86-64 later (Recommended)").  (2) Binds: any
  pointer-sized UNSIGNED in __DATA naming a libSystem symbol is bound in place, as both linkers bind
  it (user: "Any data word (Recommended)").

## Scope decision

All three arches (user, 2026-10-17: "All three arches (Recommended)"): stages 3 and 4 (the x86-64 and arm32
assembler operators) and the x86-64 / arm32 halves of stages 5–7 are in the series, as written above —
bnld links clang-compiled C objects on every target.
