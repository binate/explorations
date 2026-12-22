# Plan: mistakes with an identity of their own

Status: in progress (work-1, from 2026-12-22).  The todo entry is "An assignment over a mistake still reports beside
a function value, a struct type or a string literal's array, ..." (claude-todo.md), whose last paragraphs say why:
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

## Stage 1: mistakes with an identity (types, check)

- types: two error types are identical only when they are the same object (identicalStep returns at `a == b`; the
  TYP_ERROR leaf otherwise answers false, not "same kind").  `types.NewMistake()` makes a fresh one, printed
  `<error>` as the singleton is, so messages do not change.  TypError() stays the anonymous mistake: an expression's
  error, a composite written over a mistake (`*Undef1`, `[Undef1]int8`, which resolve_type collapses to it);
  anonymous ones are one object, identical to each other as today.
- check: a keyed mistake for
  - a type name that fails to resolve (undefined, no type, a generic without arguments): the mistake of that
    spelling in that package -- a table on the checker keyed by (package path, name), qualified names by (the
    qualifier's package, name) -- so every use of `Undef1` is one mistake, `type E = Undef1` and `type G = Undef1`
    included;
  - an alias whose target resolves to the anonymous error (`type E = [Undef1]int8`, `type E = *Undef1`): a mistake
    of its own, so each such alias is one mistake wherever it is used.
- Substitution keeps a leaf as the same object (substLeaf), so an instance's parts keep their mistakes.
- Risk: code comparing types by identity without an error guard may report more where two distinct mistakes meet, or
  treat them otherwise.  Found by check's and repl's suites, the conformance error tests, and the cascade probes of
  the walk's reviews, run before and after.
- Tests: identity of two mistakes and of one mistake's uses (Identical, IdenticalStrict); instances over distinct
  mistakes kept apart, over one mistake shared; messages unchanged.
- Lands alone if its validation and review are clean.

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

## Left in the entry

The `readonly` around an undefined name (`type E = readonly Undef1` resolves to the anonymous error), a composite
written over a mistake inline (anonymous: `W[[Undef1]int8]` twice is one instance, `[Undef1]int8` and `[Undef2]int8`
too), the upcast and pointer-to-generic forms.
