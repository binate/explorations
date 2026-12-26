# Plan: mistakes with an identity of their own

Status: done 2026-12-25.  Stage 1 landed; stage 2 archived 2026-12-23 (its second round, below); the stage 1
follow-up landed 2026-12-25 (binate `07745455c`); an assignment over a mistake reporting nothing more landed
2026-12-25 (binate `049107a83`; user: "Land as is (Recommended)").  The done entry is "An assignment over a mistake
still reports beside a function value, a struct type or a string literal's array, ..." (claude-todo-done.md), whose
middle paragraphs say why stage 2 was tried:
its walk (not landed) reads each alias of the error type as one type, and three review rounds found genuine errors
it hides because every mistake is one type.  Decided 2026-12-22 (user: "yes, go ahead; let's do (b) for bug 7"): fix
that root first, then land the walk over it, with its occurs check's and the DAG's costs fixed.

## The problem

A type that fails to resolve is the one error type (`types.TypError()`, TYP_ERROR), and identity's leaf rule takes
two types of one kind as identical, so Identical and IdenticalStrict take any two mistakes as one type.  Instances
are interned by IdenticalStrict on their type arguments (funcInstKeyEq, typeListsIdentical), so `W[E]`, `W[F]`
(`type E = Undef1`, `type F = Undef2`) and `W[[Undef2]int8]` are one instance; main's own message for
`@func(W[E], E, F)` to `@func(W[F], int, bool)` prints both first parameters as `W[E]`.  A walk reading each mistake
as the type standing across from it cannot tell two mistakes apart, so it reads two as one (a genuine error hidden)
or one as two (an extra error).

## Stage 1: mistakes with an identity (types, check) -- landed 2026-12-22, binate `22a135c43`

First version (2026-12-22, not landed): Identical and IdenticalStrict took two mistakes as two types.  Its review
found every identity check then reporting where two mistakes meet -- function-value and struct assignments,
comparisons, `same`, casts, switch cases, an impl's signatures, interface parents, constraints, the
`.bni`-against-`.bn` checks (`f: parameter 0 type mismatch: .bni has A but .bn has A`) -- and an alias over a
mistake made a new one at each of its resolutions (a `.bni`'s two).  Decided (2026-12-22; user, offered that, fixing
every check, or stopping: "Third mode"; and, offered one mistake per alias or per written type: "One per written
type"):

- types: identity gets a third mode, IdenticalExact: IdenticalStrict with two mistakes one type only when they are
  one object.  Identical and IdenticalStrict take any two mistakes as one type, as on main, so no other check sees a
  difference.  Two instances of one generic declaration compare by their type arguments, strictly (in the exact
  mode, exactly), not by their names, which spell the arguments as written (`W[E]`, `W[F]`): interning makes two
  objects of one generic's instances only over two mistakes, so every other check still finds those identical.
- check: instance interning (funcInstKeyEq) compares type arguments with IdenticalExact, so instances over two
  mistakes are two; the assignment walk (stage 2) compares readings with it.
- check: a mistake is the type as written that failed, in its package (mistakeNamed, keyed by the package's path and
  the type's spelling): a type name that names no type (a qualified one by the package its qualifier names, or as
  written when that names none), a composite written over a mistake (`*Nope`, `[Undef1]int8`, `readonly Nope`, which
  resolve_type collapses to the error type), an alias over a mistake with no name (by its target as written).  So
  `type E = [Undef1]int8` and `type F = [Undef1]int8` are one mistake, an alias's mistake is one at each of its
  resolutions, and `W[[Undef1]int8]` written twice is one instance.  A spelling (typeExprKey) covers the type
  expressions and the array lengths' expressions; one it cannot spell is keyed by its position, a mistake of its
  own.
- check: a type argument that is a mistake satisfies any constraint (no "does not satisfy constraint" after it),
  which instances over two mistakes would otherwise report twice.
- Tests: identity of two mistakes (Identical, IdenticalStrict alike; IdenticalExact apart); one mistake per written
  type and per name (also through two import names of one package); instances over two mistakes two objects, yet
  identical; none of the review's forms reporting more than main.  The validation compares the reviews' probes (the
  walk's 544 and stage 1's review's) with main: no error added.

## Stage 2: the walk over it (the entry's attempt, reworked)

- Readings keyed by the mistake (the error type an alias chain ends at, or a keyed mistake standing bare), not by
  alias roots: aliases of one name are one mistake without ties.  The anonymous mistake reads nothing.
- Two mistakes standing across from each other are tied (union-find over mistakes, as now over alias roots).
- The occurs check once, after the walk, over the classes' readings (a cycle among the classes, linear in the
  readings), not on each reading (cubic in a chain of readings).  A named type is followed through its underlying by
  value (a struct's fields, an array's element, its underlying itself), not through a pointer, a slice or a
  function: such a type may hold itself only through those.
- The pair's check after the fill walks a DAG-shaped type as a tree (Identical, exponential in its depth): measure
  it on main's valid twin; if main's is exponential too, memoize identity over the pairs a walk has compared, in
  types.
- Tests: the attempt's (TestCheckFillMistakeForms, TestCheckMistakeReadOnce, TestUndecidedPair*), the reviews'
  hidden-error and extra-error forms (two mistakes, instances over them), a chain of 4,000 readings, a DAG of 32
  levels.

First version (2026-12-22, not landed): its review found genuine errors hidden that main reports -- two mistakes
inside a type argument with a dependent length never tied (argsAlike's dependent route compares loosely), a mistake
read as an instance whose body holds it (the occurs check walked only an instance's arguments), one struct with a
field of an error with no identity reached twice (`type S = struct { a [...]int8 }`, `@func(S, S)`) -- an extra
error main does not give, for a named type holding the mistake through an instance's arguments
(`type Node struct { kids vec.Vec[E]; v int }`), and the check after the fill still exponential on a DAG that fits
(readonlyBreaks and its kin walk it as a tree; main's valid twin too).  Decided (2026-12-23; user, offered
simplifying in one more round, landing as is, or dropping stage 2: "Simplify, one more round"; and, offered
following the spec rule or dropping the by-value distinction: "Follow the spec rule"):
- every error with no identity (the anonymous mistake) is read as one mistake, once, like any other (user, offered
  that or deciding such a pair as written, which adds an error main does not give for `*W[W[int, int]]` to
  `*W[W[int]]`: "One mistake"), and the remaining failed type expressions (`[...]` outside a literal, a bare
  interface name, a generic interface's instance as a type) are mistakes of their own, keyed by their spelling (a
  stage 1 follow-up, its own commit; an invalid type expression, which no test reaches, stays anonymous);
- argsAlike's dependent-length route compares leaves exactly (two mistakes two types);
- the occurs check follows type.named.value-acyclic: inside a named type, its underlying -- an instance's with its
  type arguments substituted -- by value (fields, array elements, aliases, `readonly`); outside named types, every
  part, an instance's arguments included;
- the readonly and assignability pair walks after the fill compare a pair once, as identity's does (main's valid DAG
  twin gains too);
- the occurs check computes the classes each type holds once;
- if the next review finds a new class of hidden error, stage 2 is archived.

Second round (2026-12-23, not landed; binate branch `archive/20261223-mistake-identity-stage2`, above the stage 1
follow-up): the decisions above, and fill, undecidedPair and holdsOf walking from stacks of frames rather than calls
(written recursively, they overflowed bnc's stack on a mistake read as a chain of 4,000 levels of struct and pointer
aliases, past the nesting limit, or as the first of 20,000 aliases of int).  Its review found a new class of genuine
error hidden, so stage 2 is archived, as decided: a mistake read as a type its declaration cannot name -- a type
parameter of the generic whose body holds the assignment (`type E = Undef1`; in `func k[T any]`,
`struct { a E; b int }` to `struct { a T; b int }`, or `@func(E)` to `@func(T)`, which main reports), or a type of a
package importing the mistake (a `.bni`'s `type E = Undef1`, `@func(brk.E)` to `@func(mine)`).  main already hides
the pointer and instance forms (`*E` to `*T`, `*W[E]` to `*W[T]`).  The review also found extra errors main does not
give: the occurs check entering a named type through a pointer (`type N struct { b E }`, `@[]E` to `@[]@[]N`),
`readonly E` read for E (`*readonly E` to `*E`), and two different errors with no identity read as one mistake
(`*W2[W[int, int], W[int, int, int]]` to `*W2[int, bool]`: a wrong number of type arguments and a non-generic head
still give the anonymous error, in check_generic_type.bn and check_generic.bn, so the stage 1 follow-up misses
them); and a cost, argsAlike's dependent-length walk at each struct or signature level (the review measured 88.8 s
at 450 levels of 16,000-field structs, 8.7 s on main).
What was left then: the stage 1 follow-up (a bare interface name, a `[...]` array and a generic interface's
instance used as a type, each a mistake of its own), and how the cascade over mistakes goes on.
Decided (2026-12-23; user, offered extending the stage 1 follow-up to the three type-expression failures that still
give the anonymous error, landing it as is, or archiving it too: "Extend, then land (Recommended)"; and, offered an
assignment over a mistake reporting nothing more, keeping main's cascade, or a scope-aware stage 2: "Report nothing
more (Recommended)"):
- the stage 1 follow-up also keys a generic instantiation whose head is not a name, whose head is not generic, or
  whose number of type arguments is wrong (check_generic_type.bn) by its written type, then lands; the two
  expression-context sites in check_generic.bn have no written type and stay anonymous;
- an assignment either side of which holds a mistake already reported reports no further error -- one mistake, one
  error, as TestCheckOneMistakeOneError asks -- replacing main's partial retry; a genuine error beside a mistake,
  one no reading of it explains too, shows once the mistake is fixed.  It reverses two landed decisions the first
  question left out, so they were put to the user (2026-12-23; offered flipping both, keeping the errors the
  outermost types decide, or keeping main's cascade: "Nothing more, flip both (Recommended)"): binate `940832884`'s
  genuine errors beside a named type over a mistake (`var m int = a`, `var p *E = 5` with `type E Nope`;
  TestCheckTypeOverMistakeKeepsGenuineErrors, TestCheckMethodsOnTypeOverMistake) and `69738a82f`'s beside an
  instance over one (a `readonly` below a pointee, raw to managed, another generic;
  TestCheckInstanceOverMistakeOneError) become silent, their tests flipped.  A side holds a mistake through aliases,
  unnamed composites, instance arguments, or as a named type declared over one; a named type with a mistake only in
  a field stays nominal.

The stage 1 follow-up landed (2026-12-25, binate `07745455c`), extended as decided: a bare interface name, a `[...]`
array outside a literal, a generic interface's instance used as a type, and an instantiation whose head is not
generic or whose number of type arguments is wrong are each the mistake of their written type
(TestMistakeIdentityOtherErrors, TestMistakeIdentityGenericErrors); a head that is not a name is keyed too, though
the parser builds an instantiation over a name only.  Next: an assignment over a mistake reporting nothing more.

## Left in the entry

The `readonly` around an undefined name (`type E = readonly Undef1` resolves to the anonymous error), a composite
written over a mistake inline (anonymous: `W[[Undef1]int8]` twice is one instance, `[Undef1]int8` and `[Undef2]int8`
too), the upcast and pointer-to-generic forms.

## Landed

An assignment either side of which holds a mistake reports nothing more (binate `049107a83`): AssignableTo's retry
(fillMistakes) and undecidedBeside are gone, holdsMistake decides.  Its review raised four readings, confirmed with
the landing: a named type over a composite holds its underlying type's mistake beside an unnamed composite and as a
string literal's or a function's target, and is nominal beside anything else; a cast over a mistake is quiet; ==
beside a mistake judges both operands; a comparison over a mistake is the error type.  binate `00c602ea6`'s
switch-case mismatch is reversed as well.  The `readonly` around an undefined name, probed after the landing, is a
mistake of its own spelling since stage 1, only not wrapped in `readonly`, which nothing reads now; no entry is
filed.
