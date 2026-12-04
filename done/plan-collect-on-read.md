# Plan: collect a type where its structure is read

Status: done 2026-12-04 (temp-5; user: "yes, do the audit"): stage 0 binate `2bd6b0d4f`, `6580e372e`; 2a
binate `c147c4c88`; 2b (the sweep) and 3 binate `8c0102d00`.  Known gaps in the progress notes below.
Fixes the variable form of claude-todo.md's "A constant read while it is being resolved, where its value is not
needed, is a false constant definition cycle" (with its local twin), the false cycles a type collected too early
makes, and readers that meet a type collection has not reached.

## 1. The problem

While a package's declarations are collected (DeclBatch.Collecting), a named type declared later may not be
collected yet: a TYP_NAMED with a nil Underlying.  A check that reads such a type's structure -- its kind, its
elements, its fields, whether it compares -- finds nothing there.  Today two things cover for that:

- A variable defined on demand has every type its type holds by value collected (readyHeldTypes,
  check_decl_batch_var.bn), whether or not anything reads them.  That is too early: with `type U struct { u
  [K]uint8 }`, `type T2 struct { d [K]uint8 }`, `var V [3]T2` and `const K = 16 + len(V)`, U first, defining V
  collects T2, whose length reads K while K is being resolved -- a false cycle, though `len(V)` needs only V's own
  array (spec decl.var.type-acyclic).  And with `type T struct { n [sizeof(S)]uint8 }`, `func (t T) m() [3]int`,
  `type S struct { a [len(V[0].m())]int }` and `var V [2]T` declared after S, collecting T reads S's layout while S
  is being collected: a false cycle, though the method's result needs no T.
- `len`, an index, a slice, a range and a dereference collect the type they read (readyValueType,
  check_layout_not_built.bn; stage 0), and a member read collects the type it reads a field from (readyMemberBase).

A variable collected in its turn has nothing collected for it, so any other reader of its value meets the
uncollected type ("in-turn" readers: `V == V` with `var V [2]X` collected in its turn is "its element type has a
slice, interface, or function" on main).

## 2. The rule

A type collection has not reached is collected where a check reads its structure, not where a value of it is
formed, and not where a variable holding it is defined: readyValueType (the type's spine -- named types'
underlying types, aliases, readonly -- for a read of the value's own kind or shape), and for a read of everything
the type holds (a comparison of aggregates), all of it.  A value formed and passed on -- a method's receiver, an
address taken, an argument of an identical type -- collects nothing.  A type being collected is that type's cycle
where its structure is read (valueTypeNotBuilt), as now.

## 3. Stages

0. `len`, index, slice, range, dereference (landed: binate `2bd6b0d4f`, `6580e372e`).
1. Find the readers.  Build a variant with readyHeldTypes reduced to a variable's spine, and run a matrix of
   probes, one per kind of check, each applying it to a value whose type collection has not reached -- held by a
   variable defined on demand (declared after its reader), and one collected in its turn -- inside a function
   literal in a headless `len` operand of an array length, against main.  Each one that differs names a reader;
   find its site in the checker.  Kinds: unary and binary operators (arithmetic, bitwise, logical, shifts),
   comparisons (scalars, aggregates, pointers), `cast` / `bit_cast` / `unsafe_cast` (operand and target),
   conditions (`if`, `for`), switch tags and cases, assignment and `:=`, `var` with a declared type, call
   arguments and results, `return`, composite literal elements and fields, a call of a function value, method
   values, `box` / `make`, `sizeof` / `alignof` of a value's type, type assertions, string conversions.
2. Make each reader found collect what it reads: readyValueType for the spine, and for a comparison of
   aggregates every type the operands hold.  Tests: a unit test per reader (the probe), against main's result.
3. Reduce readyHeldTypes to readyValueType at a variable's definition (the variable form): the forms in
   claude-todo.md compile (K = 19), the method and address forms above no longer cycle, and every stage 1 probe
   and the earlier review probes (scratch rvv/, rv3/, s3/) give main's result or better.  Spec: none expected
   (decl.var.type-acyclic already says `len(e)` needs only the array its length is read from).

Each stage lands on its own, reviewed.

Progress (2026-12-03): stage 1's matrix (68 probes) named five readers -- AssignableTo's named <-> unnamed decay and
nil, a call through a named function type, cast, and comparisons (all a compared type holds) -- and stages 2 and 3
done together then removed every difference from main on it and on the earlier probes.  Its review found more
readers the matrix had no probe for: `present`, `same`, a type assertion and a type switch, unsafe_cast (its
interface tests before its readiness), a string literal assigned to a named type, a function literal's named
destination (checkExprWithFVHint), a variadic spread -- each a valid program rejected once a variable's held
types were no longer collected at its definition -- and a new false cycle where AssignableTo collected a named
source an interface value takes (it does not decay).  So the order changes:

- 2a. The readers found so far, with the eager collection at a variable's definition kept: only a variable
  collected in its turn gains (it had nothing collected), and a probe of each reader against main shows no
  regression.  Landed 2026-12-04 (binate `c147c4c88`).
- 2b. A sweep of every structural read of an operand's type in pkg/binate/check -- the 65 `types.StripWrappers`
  calls, the 10 `ComparabilityKind` calls, `isInterfaceValueType`, the `.Underlying` reads, the Type predicates
  (`IsInteger`, `IsNillable`, ...) -- each judged: is it a value's type that can be a type collection has not
  reached while declarations are collected, and does the check need its structure?  Each that does collects it
  (readyValueType, or readyHeldTypes for a walk of all it holds); a probe per site.
- 3. Then reduce the definition's collection to the spine, as above.

## 4. Risks

- A reader stage 1 does not find rejects a valid program whose value is read inside an array length or a
  constant while declarations are collected (a function literal's body there can hold any code).  The matrix is
  the defence; a missed kind is the residual risk, as it is today for a variable collected in its turn.
- Collecting where a structure is read can still collect earlier than the spec needs where the read itself is
  not needed by the value being found; such a cycle would be the read's, reported as today.
