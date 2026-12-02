# Plan: type and interface shadowing at the REPL prompt

Status: DRAFT for discussion (2026-10-09, work-6).  User decisions (2026-10-09): semantics 2, 3, 4 and 5
below as proposed ("2/3/4/5 sound fine"); 6 — distinguish an old and a new T in diagnostics: "ideally,
yes"; generic types IN scope ("7: yes").  Approach A vs B: an adversarial review first (user: "get an
adversarial review of approach A vs B").  Todo entry: "REPL redefinition of types and
interfaces, and across kinds: shadowing (the design) is not implemented".

## Goal

claude-notes.md ("Redefinition in the REPL"): a compatible redefinition replaces; an incompatible one
shadows — "existing instances retain the old layout/type definition".  Functions, variables, generic
functions and methods of generic types do this today.  Types and interfaces do not: `type T …` over a
bound T, an interface over a bound interface, and any declaration across kinds with a type or an
interface on either side are rejected at the prompt (check/check_redefinition.bn, rejectRedefinitions).

## Why types are harder than variables

A named type's identity is its qualified name (types.NamedIdentityName: `main.T`, or the underlying
struct's name), and every layer keys on that name:
- the checker (Identical, method sets, impl lookups, the generic-instance cache);
- IR-gen (the struct / alias / interface registries, `__dtor_T` / `__copy_T` helper names, method
  symbols `main.T.M`, value-receiver thunks, impl rows, typeinfo records);
- the VM (function index by name, vtables and typeinfo looked up by name at box / assert time).

Two definitions of `T` must therefore differ in name somewhere.

## Approach A — rename the OLD definition out of the way (as variables are)

Give the old type a hidden name (`__repl_shadowed_3_T`) everywhere it is registered: the checker's Type
object, IR-gen's registries, the FuncSigs of its methods and helpers, the VM's functions (methods,
helpers, thunks), its vtables and typeinfo.  The new definition then takes `main.T`.

Cost: every layer's name-keyed state is renamed after the fact, including state already lowered into
the VM (vtable / typeinfo names consulted at run time), and IR-gen must emit the old type's helpers again
under the hidden name for new code that drops an old value.  Many places, each a chance of a stale name.

## Approach B (recommended) — the NEW definition takes a fresh internal identity

A shadowing definition of `T` is registered under an internal name the user cannot write
(`__repl2_T`: names beginning with `__` are reserved for the compiler, mangle.IsReservedIdentifier),
and the session's name `T` is bound to it from then on.  Nothing already registered changes: the old
`main.T` keeps its layout, methods, helpers, impls, vtables and typeinfo, so existing values and code are
untouched by construction.  Everything emitted for the new type is named after `__repl2_T`, so nothing
collides.

What it needs:
1. **Checker**: at the prompt (c.AllowRedef), a type / interface declaration over a bound complete type /
   interface that is not a compatible redefinition (below) creates its Type under the internal name and
   binds the scope name to it; the rejection (rejectRedefinitions) is lifted for that case.
2. **IR-gen sees the internal name**: IR-gen resolves type expressions from the AST by name (resolveTypeExpr
   → its registries), so a later prompt's `T` must reach IR-gen as `__repl2_T`.  Proposal: where the
   checker resolves a type name to a type whose internal name differs from what is written (TEXPR_NAMED,
   a method receiver, a method expression `T.M`), it records the internal name on the AST node (as it
   already rewrites nodes, e.g. lowerUnsafeIndex), so IR-gen needs no REPL-specific map.
3. **Display**: diagnostics, REPL notices and the runtime type names (typeinfo records, which fmt and
   assertion panics print) show `T`, not `__repl2_T` — a display rule that drops the internal prefix.  When
   an error involves both an old and a new `T`, the old one should read distinctly (e.g. "T (shadowed)").
4. **Warning**: "warning: type T shadowed (incompatible definition); existing values and code keep the old
   type", as for functions and variables.

## Semantics to decide

1. **Compatible redefinition of a type**: proposal — a definition identical to the current one (same
   underlying type, structurally) is accepted and keeps the existing type (no-op: methods and impls stay).
   Anything else shadows.  (Alternative: "same layout" counts as compatible — but a field rename then
   changes meaning under existing code, so identity of the definition seems right.)
2. **Methods and impls do not carry over** to the new type: it starts with none; the user re-declares
   them.  Old-type methods stay callable on old values.  A `func (t T) M()` typed after the shadow is a
   method of the new T.
3. **Interfaces**: the same — an identical method set (and parents) keeps the interface; otherwise the new
   one shadows it; old impls stay with the old interface; boxes made before keep dispatching.
4. **Across kinds** (a type over a constant / variable / function name, or the reverse): with distinct
   identities per definition these become ordinary shadows — a variable over a type name renames nothing
   of the type; a type over a variable name shadows the variable as variables are shadowed today
   (shadowRebound, "redeclared as a type").
5. **Mixing old and new values** is a type error (they are different types), reported with the
   distinguishing display of (3).
6. **Generic types**: in scope, or rejected for now?  (A generic type's instances, its stashed declaration
   and methods are keyed by name too — a shadow would need the same treatment through the instance cache.)

## Order of work (proposal)

1. Non-generic types (checker identity + AST internal name + display + warning), with REPL and e2e
   tests over values, methods, impls and helpers of both definitions.
2. Interfaces.
3. Across kinds.
4. Generic types (or keep them rejected — decision 6).

## Adversarial review of A vs B (2026-10-09) — recommends B

**A is unworkable without a VM rework**: the VM resolves vtables (`BC_IFACE_VALUE`, findIfaceVtable,
first match; upcasts rebuild the name from the source vtable's, swapIfaceSuffix) and typeinfo / iface-id
data symbols (`BC_DATA_SYM_ADDR`) BY NAME AT RUN TIME from strings baked into lowered bytecode.  Renaming
the old type's entries breaks old code (it finds the new type's, or none); not renaming them makes the new
T collide (materializeTypeInfos skips an already-registered symbol, so new T would share old T's typeinfo;
first-match vtables).  LowerOneFunc also replaces a same-named function in place.  A's rename set never
closes (instance names, nested helper names, method symbols, thunks, impl rows, typeinfo / name-blob /
field-table symbols, borrowed-key indexes), and each miss is silent corruption.

**B refinements:**
1. Mint an internal name whenever the session name was EVER a type or an interface (not only "over a bound
   complete type"): `type T`, `var T`, `type T` would otherwise collide with the first T's state.
2. Do not rename AST names in place (parked declarations are re-checked; rollback and messages read AST
   names; clones clear checker-output fields): record the checker's resolution in separate fields on
   TypeExpr / Expr / Decl, set or cleared on every resolution.
3. Make IR-gen misses loud: panic on an unrecorded name when a checker is attached, and instead of its
   `TypInt()` fallbacks (which silently turn a missed type into int).

**IR-gen sites that read type names from the AST** (all must take the record): resolveTypeExpr
TEXPR_NAMED (var/param/result/field types, composite heads, make/sizeof/alignof/cast, assertions, type
switches); TEXPR_INSTANTIATE heads; `*I`/`@I` bases (isInterfaceTypeExpr / ifaceTypeForName);
exprToTypeExpr (type args written as expressions: gen_generic, gen_defer_build, gen_method_value*,
gen_util `Box[int].M`); method expressions (funcRefName → methodExprName); method receivers
(recvTypeName / methodQualName / methodSig — a miss names the method `main.T.M` and REPLACES the old
method in the VM); genericMethodRecvName; impls (collectImplsFromDecl, recvBaseNameAndPkg, listed
interface refs); interface parents / alias targets; declaration names (GenTypeDecls, genReplTypeDecl,
registerTypeDeclEntry, preRegisterNamedTypeDecl, the REPL forward-type paths, interface registration,
generic stashes); alias ordering in a group (typeDeclDepNames / findNonStructTypeDecl).  Generic
association by NAME TEXT must become association by declaration: checker recordGenericMethod,
copyPlaceholderMethods, checkTypeInstance, findGenericDeclKeyed; IR-gen stashReplGenericMethod,
ensureInstantiatedMethods, lookupGenericTypeDeclPkg / lookupGenericIfaceDeclPkg, irInstantiationFromChecker
(re-looks up by d.Name though it holds d).  Checker resolution sites that must record: resolveNamedTypeExpr,
typeArgOrInterfaceFromExpr, the method-expression base, resolveTypeInstantiation heads.  Records, not an
IR-gen session map: a generic instance's methods are checked when it is first named but emitted later, so
a map consulted at emission would disagree with what was checked.

**Variant C2** (the reviewer's "principled fix"): IR-gen maps the checker's resolved TYPE (an id on the
TypeExpr, through irTypeFromChecker) instead of looking names up again — most type-position sites
disappear (declaration / receiver naming still need the internal name), but it changes IR-gen for every
compile, not just the REPL.  Size unverified.  Rejected: C1 (a generation in the Type's identity, Name kept
T — every identity function must learn it, any miss merges the types) and C3 (a synthetic package per
generation — breaks same-package rules).

**Display:** give the checker's Type a display name; when T is shadowed, mark the OLD type's ("T
(shadowed)").  The same-short-name fallback (errCannotAssign → QualifiedTypeName) would otherwise print the
internal name.  Runtime names (typeinfo record name, read by fmt `%T` and assertion panics; the assertion
panic's target name): the old type's is already in VM memory as `main.T`; the new one could read `main.T#2`
or be stripped to `main.T` (indistinguishable) — DECISION.

**Open risks / decisions:**
- Late binding: a generic declared before the shadow but first instantiated after resolves T to the NEW
  type (its signature and body resolve in the live session scope); a parked declaration resolves T when
  retried.  Consistent with records (no corruption), but not "existing code keeps the old type" — DECISION
  (relates to the open "generic bodies after a rebinding" question).  User (2026-10-14), to (B) for generics with parked declarations unchanged: "That sounds good".  A generic
  resolves its names (type and value) where it was declared — instances reuse the declaration-time check's
  records; a parked declaration resolves when it completes (plan-irgen-checker-types.md decision 7).
- The identical-redefinition comparator must compare modulo self / mutual references (`type T struct {
  next @T }`, groups).
- Audit the places that treat `__` names as compiler-generated (isInjectableStructDtor,
  WriteStructLeafToken, findAnonStruct).

## Stage 8 of plan-irgen-checker-types.md (2026-11-27, work-6) -- approach B, now

What the IR-gen stages left in place: IR-gen takes every type from the checker's records (stages 1-7), registers
a declaration under the name its record carries (5c-1: declaredTypeName = the checker Type's bare name), names a
method after its receiver's record (5d-1) and an impl row after its receiver's and interfaces' records (5d-2),
takes a declared type's fields / underlying / method set from its record (5c-2e-1), and registers a type it meets
unregistered from the checker's type (5c-2e-2).  So a definition whose checker Type carries an internal name
(`__repl2_T`) is registered, emitted and dispatched under it with no IR-gen change of the kind the review above
listed -- the IR-gen work left is the audit of `__` names and the runtime name.

Decisions:
- Semantics 1 (compatible redefinition): a definition identical to the current one keeps the existing type (and
  its methods and impls); anything else shadows -- claude-notes.md "Redefinition in the REPL" (a compatible
  redefinition replaces, an incompatible one shadows; for a type, compatible is the same type).
- Runtime name (2026-11-27; user, asked whether the new type prints `main.T` or `main.T#2`: "main.T, as written
  (Recommended)"): the new type's typeinfo name, which `reflect.TypeOf(x).Name` reads and fmt prints, is
  `main.T`; an old value also reads `main.T` (its typeinfo is already in the VM).  Diagnostics still mark the
  old one "T (shadowed)" (decision 6 above).
- Two shadowed versions in one diagnostic (2026-11-28; user, asked how `o2 = o1` reads after three
  definitions of T: "Number versions (Recommended)"): `cannot assign T (shadowed #1) to T (shadowed #2)`, #k the
  k-th definition of T in the session, numbered only when two shadowed versions would read alike; an instance
  with a shadowed argument reads from its arguments (`Bx[T (shadowed)]`).
- Identity is decided by lookups (8-1 review, 2026-11-28): the shadow is bound as the declarations' type names
  are registered, before anything in the input or retried group resolves the name, and a definition is the
  type's when its type expression, read by lookups alone, denotes the old type's parts.  An array length other
  than a literal or a constant's name is not read, so such a redefinition shadows.
- A prompt `type ( ... )` group (2026-11-28; user, asked how a group whose members redefine session types
  reads: "Members in order (Recommended)"): its members are checked one per line, in order, so a later member
  reads an earlier member's new definition (e2e type-redefinition-group-in-order).  Revised 2026-11-30 (user,
  shown that in order a mutually recursive pair cannot be redefined -- each member reads the later ones' old
  definitions, and retyping the group shadows both again every time -- and asked between members together, also
  a line's type declarations together, or in order: "option 1 sounds right"): a group's members are read
  together, as in a file -- a name of another member means its new definition -- and still checked one by one;
  a line's declarations stay entries of their own.  Done (binate 6cf3a8d2e, 2026-11-30): a member that uses a
  later member's name waits for it, so a mutually recursive pair is redefined together, and the same group typed
  again keeps both.

Steps:
- 8-1: a non-generic type -- DONE (binate 6ceafe09c, 2026-11-28).  Checker: at the prompt, a `type T ...` over
  a session type T that is not identical
  mints the internal name `__repl<N>_T` (no '.': checkerBareName cuts at the last one), binds T to it, and the
  type-over-type rejection (check_redefinition.bn) goes for that case; an identical one is a no-op.  Display:
  diagnostics print the internal name as `T` and an old shadowed type as "T (shadowed)"; typeinfo names drop the
  internal prefix.  The REPL warns ("type T shadowed (incompatible definition); existing values and code keep the
  old type").  IR-gen: the audit of names treated as compiler-generated (`__`), and a method expression `T.M`
  named from its record (5d-1 review note a).  Tests: e2e/repl.sh cases with values, methods, impls, helpers
  (destructors) and `%T` of both definitions.
- 8-2: interfaces -- DONE (binate 8145c9f42, 2026-11-29).  An interface declared again with the same methods (names
  and signatures) and parents, each in any order, keeps it; any other shadows it under an internal name, decided by
  lookups in 8-1's fixed point, so an interface whose parent the input shadows is shadowed too.  Uses of a session
  interface are recorded (a declaration typed after a parked redefinition waits for it); an impl key names a
  session interface as written and a shadowed one by none (a use needing an impl of it is an error, not a wait).
  Open, asked 2026-11-29: whether an `any` parent counts (`interface I : any { M() int }` over `interface I { M()
  int }` shadows today).
- 8-3: across kinds -- DONE (binate a5770dc2f, 2026-11-29).  A type or an interface over a variable, a constant, a
  function or an import, a type over an interface or the reverse, and a variable, a constant or a function over a
  type or an interface shadow the old binding; values and code made before keep it, and the REPL warns "<old>
  shadowed (redeclared as a <kind>)".  A type or an interface takes the name unless the session ever bound it to a
  type or an interface, whose registrations have it (then an internal name).  Still rejected across kinds: an alias,
  a forward declaration, a generic function, a name a generic type or interface is stashed under.  A use of a name
  as a type or a receiver is recorded even when the name is a value now, so a declaration typed after a parked
  redefinition across kinds waits for it.  Open, asked 2026-11-29: whether a function shadowed by a type or an
  interface should warn (it does not, as when an import, a variable or a constant shadows one).
- 8-4: generic types -- DONE (2026-11-30: 8-4a .. 8-4d below; "today" below means before 8-4)
  (decision 7 above: in scope; the instance cache and stashes key by declaration --
  stashedGenericDecl's identity match, 5d-2 review note).  Today every generic redefinition is rejected, an
  identical one too ("cannot redefine type Box"), and so is every across-kinds case naming a generic type or
  interface; a method of a generic type typed again replaces it.  Decisions (2026-11-29; user, asked whether
  `type Box[U any] struct { a U }` over `type Box[T any] struct { a T }` keeps the type: "Same type, kept
  (Recommended)"; asked whether a type over a generic function's name and a generic function over a type's,
  rejected today, go into 8-4d: "Include in 8-4d (Recommended)"): a generic is identical when it has the same
  number of type parameters with the same constraints and the same definition, its parameters matched by
  position (their names do not count).  Steps:
  - 8-4a -- DONE (binate 495e60106, 2026-11-30): a generic type's methods and parameterized impls are its by
    declaration, not by the receiver's name text, with no change in behavior -- so two declarations can share a
    name.  The checker records each member's type when it resolves the member's receiver (GenericMethodEntry.
    TypeDecl; c.Generics.ImplDecls / ImplTypes for impls, kept past a .bni build's dropBniImpls) and answers
    Checker.GenericMemberType; IR-gen asks it once per stashed member (GenericMethodTypes / GenericImplTypes).
  - 8-4b -- DONE (binate 8cb1b5b0c, 2026-11-30; its review's two parked-declaration bugs fixed in it: a use of
    `B[int]` waits for a parked redefinition of B, and a declaration parked on a field `B.x` is retried when a
    redefinition adds it): a generic type over a generic type: an identical one keeps it; any other shadows it --
    the new
    declaration is stashed under an internal name its instances are named from (`__repl<N>_Box[int]`), the
    session name's lookups find it, and the old one stays stashed for the records naming it (its instances, the
    generics declared before the shadow: decision 7).  Display `Box[int]`, `Box[int] (shadowed)`; the REPL warns
    as for a type.  Found by the name still, after 8-4a (its review, 2026-11-30), which 8-4b must move to
    the declaration or to the session name's current one: the generic's placeholder (methodBaseTypeForDecl,
    lookupMethodFuncType, resolveGenericReceiverDecl's), a copied method signature's or an impl instance's
    receiver re-resolved in the defining scope (copyGenericMethod, resolveImplForArgs), batchGenericOf,
    sessionTypeName's pending keys, and in IR-gen the source-level instantiation (lookupGenericTypeDeclPkg)
    and instMethodDecl's receiver copy.
    Design (2026-11-30):
    - The session name binds a generic type's placeholder (preRegisterTypeNames), a scope binding the session
      versions (noteRebinding), so the shadow rebinds the name, as 8-1 does a type's (shadowRedefinedTypes): to
      a new placeholder named `__repl<N>_Box` (ShadowName), which the new declaration is stashed under.  The REPL
      then warns as for a type (ShadowedBinding: "type Box shadowed (incompatible definition); ...").
    - The generic type stash gets a name per entry (beside TypeDeclPkgs): the name its instances are named from
      (mangleInstantiatedName) and lookups match -- d.Name, or the internal name.  An unqualified lookup at the
      REPL (lookupGenericTypeDeclPkg, so lookupGenericHead and the sites above that go through it) reads the
      name's binding in the scope it resolves in: a placeholder with an internal name names the stash entry of
      that name.  As the binding is versioned, a generic declared before the shadow (its view) reads the old
      placeholder, so the old declaration: decision 7 with no more machinery.  isGenericTypePlaceholder accepts a
      placeholder whose written name (replname.WrittenName) is the binding's.
    - IR-gen names an instance from the checker's name for the generic (genericRegName: RegisteredDeclName
      answers for a type too, the stash name).
    - Identical (kept): read by lookups alone, as 8-1 does (typeExprIs), the new definition against the old
      declaration's resolved with its type parameters abstract, each of the new declaration's parameter names
      reading the old's parameter at its position; the constraints likewise.  A kept declaration is not stashed
      again.  Display: the old generic's instances are marked shadowed (`Box[int] (shadowed)`), those made of
      it after the shadow too.
  - 8-4c -- DONE (binate f91babd0e, 2026-11-30): a generic interface over a generic interface, as 8-2 (the
    same methods and parents, each in any order, keep it).  The session binds a generic interface's name to a
    placeholder (bindGenericIface), so a declaration parked on it resolves, and a bare use is rejected.  Since
    binate `a9344a92a` (2026-12-02) every package scope binds it so, as a generic type's name, not only the
    session's.
  - 8-4d -- DONE (binate 04461a0f8 and 36b765ba9, 2026-11-30): across kinds: a generic type or interface over
    a value, an import, a non-generic type or interface or the other generic kind, and the reverse (an import
    over a stashed generic, rejected since binate
    `b06d70bda`, shadows it then); a type or an interface over a generic function's name and a generic function
    over a type's or an interface's.  Aliases and forward declarations stay rejected (8-1).
    Today each of these is rejected ("cannot redefine type B as a variable", "... interface G as a type",
    "... type Q" for `type Q[T any]` over `type Q struct`, "... function gf as a type", "... type W as an
    import").  Design (2026-11-30):
    - At the REPL a generic's unqualified lookup (lookupGenericTypeDeclPkg, lookupGenericIfaceDeclPkg) is decided
      by the session's binding of the name as the scope being checked sees it (a view as of a generation
      included; sessionScopeLookup): a placeholder of a generic of the kind looked up names its stash entry, by
      the placeholder's name, plain or internal; any other binding -- a value, an import, a type, an interface,
      the other generic kind -- means no generic of that kind (the one it shadowed stays stashed for the code
      declared before, whose view reads the old placeholder).  A head whose name is bound to a local, a
      parameter or a type parameter names no generic, at the prompt as in a file (binate `51cab2fb3`; 8-4c's
      review found the lookup passing over such a local); no binding keeps the lookup by name.
    - A generic type or interface over another kind binds the name to its placeholder as a type over another kind
      does (shadowAcrossKinds): under an internal name when the session ever bound the name to a type or an
      interface (a generic's placeholder included: everSessionTypeName), and is stashed under that name.  Another
      kind over a generic binds the name as it does over a type (8-3), a type or an interface under an internal
      name; the old generic's instances are marked shadowed (unmarked when undone: dropReplVersions).
    - An import over a stashed generic: ReplImportError stops rejecting it, and the import binds the name.
    - Generic functions: a type or an interface over one shadows it as over a function (the REPL renames the
      function and its instances out of the way: ShadowReplFunc), and a generic function over a type or an
      interface shadows it as a function does (valueShadowsType).  "Type" read to include a generic type or
      interface here, both ways.
    Commits: 8-4d-1 (binate 04461a0f8), generic types and interfaces across kinds (values, imports, types,
    interfaces, the other generic kind); 8-4d-2 (binate 36b765ba9), generic functions with types, interfaces
    and generics of either kind.
