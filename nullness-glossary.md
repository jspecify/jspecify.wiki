The following are ordered (roughly) conceptually rather than lexically. You should reasonably be able to read it from top to bottom if that's your thing.

[null]: #null
<a name="null">

  **`null`**: _(noun)_ the special [value] represented by the `null` literal. Sometimes called "the null reference", but truly represents the *lack* of a [reference]. When used as a noun, it conventionally appears in code font.

  a **null** expression: _(adj.)_ one that evaluates to `null`. An example containing both forms: "A method that doesn't accept null arguments typically throws an exception if you pass `null` anyway."

[nullness analyzer]: #nullness-analyzer
[analyzer]: #nullness-analyzer
<a name="nullness-analyzer">

  a **nullness analyzer**: an analysis program that tries to prevent [null] values from being dereferenced at runtime.

[nullness]: #nullness
<a name="nullness">

  **nullness**: (discouraged: nullability, nullity) The broad _topic_ concerning which expressions in a program might evaluate to `null`. "Nullity" is another fine word, just not the one we use. "Nullability" is long, and suggests a *binary* condition, which (as we're about to see) it's not.

[nullnesses]: #nullness
[non-null]: #non-null
[nullable]: #nullable-type
[unspecified]: #unspecified
[unspecified nullness]: #unspecified
[parametric]: #parametric
[parametric nullness]: #parametric
<a name="non-null-type">
<a name="nullable-type">
<a name="unspecified">
<a name="parametric">

  the **nullness** of a [static type]: which one of the following buckets it falls into, typically derived from the presence/absence of annotations in the source code.

  1. a **non-null** type: one that excludes `null` as a value (in practice, [null pollution] might have occurred).
  1. a **nullable** type: one that includes `null` as a value (in practice, it might never actually happen).
  1. a type with **unspecified nullness**: one for which nullness information is unavailable. One of the other three nullnesses can always be assigned, but we don't know which one. The default nullness for [nullness-applicable] [type usages] in unannotated code. ([Why aren't they just nullable?"][design FAQ])
  1. a type with **parametric nullness**: a [type variable] that *might* be substituted with a nullable [type argument]. This is any [unprojected] usage of a type variable that _isn't_ [non-null-bounded]. For example, in `Set<E extends @Nullable Object>`, the `E` in `boolean add(E e)` has parametric nullness. **Warning:** not to be confused with *parametric type* (a necessary but not sufficient condition for parametric nullness).

[null-producing]: #null-producing
[null-consuming]: #null-consuming
<a name="null-producing">
<a name="null-consuming">

  a **null-producing** augmented type: a type that is treated as including `null` when used as a [from-type]: its nullness is either [nullable](#nullable-type), or [parametric] with a null-producing upper bound.

  a **null-consuming** augmented type: a type that is treated as including `null` *when* used as a [to-type]: its nullness is either [nullable](#nullable-type) or [unspecified].

  Summary:

  | **nullness**     | null-producing? | null-consuming? |
  | :--------------: | :-------------: | :-------------: |
  |    non-null      |    no           |    no           |
  |    unspecified*  |    no           |    yes          |
  |    parametric    |    yes          |    no           |
  |    nullable      |    yes          |    yes          |

[nullable expression]: #nullable-expression
[non-null expression]: #nullable-expression
<a name="nullable-expression">

  a **nullable** expression: an expression whose static type is [null-producing]. A nullable expression is unsafe to dereference. In theory, *not* being nullable would *precisely* mean that it cannot evaluate to `null` under any circumstances. In practice, it's neither necessary (because some cases of non-nullness can't be statically recognized) nor sufficient (because [null pollution] happens) for that condition. Antonym: **non-null** expression.

[nullable expression context]: #nullable-expression-context
[non-null expression context]: #nullable-expression-context
<a name="nullable-expression-context">

  a **nullable** expression context: an expression context whose expected type is [null-consuming]. Only a nullable expression context can safely hold a nullable expression.

[more nullable]: #more-nullable
[less nullable]: #less-nullable
[most nullable]: #most-nullable
[least nullable]: #least-nullable
<a name="more-nullable">
<a name="less-nullable">
<a name="most-nullable">
<a name="least-nullable">

  **more/less nullable**: the most useful way to order the four [nullnesses] is the order shown in the table above. These phrases refer to that order. (Note that there is no order that would make _both_ columns above monotonic, so to get this ordering we treat null-producingness as the higher-order bit. This makes the ordering useful for defining the [nullness of a type variable].)

[nullness of a type variable]: #nullness-of-tv
[non-null-bounded]: #non-null-bounded
[unspecified-bounded]: #unspecified-bounded
[parametric-bounded]: #parametric-bounded
[nullable-bounded]: #nullable-bounded
<a name="nullness-of-tv">
<a name="non-null-bounded">
<a name="unspecified-bounded">
<a name="parametric-bounded">
<a name="nullable-bounded">

  The **nullness** of a [type variable]: which exactly-one of the following four classifications applies to the type variable:

  1. **non-null-bounded**
  1. **unspecified-bounded**
  1. **parametric-bounded**
  1. **nullable-bounded**

  This classification depends only on the [least nullable] of the type variable's upper bounds: if that bound is [non-null], then the type variable is [non-null-bounded], and so forth.

  (TODO: problem: a captured wildcard is a type variable too, and the lower bound matters: Compare `Predicate<? super Object>` and `Predicate<? super @Nullable Object>`. Think more on this.)

[intrinsically]: #intrinsically
<a name="intrinsically">

  an **intrinsically non-null** type context: a [type context] in which a null value is linguistically impossible; [null pollution] cannot happen. In this position, a nullness annotation cannot communicate usable information. 

  * a supertype in a class declaration
  * an `enum` constant declaration
  * an exception type listed after `throws`
  * an exception parameter type in `catch (...)` (technically not, but best treated as such)
  * after `new` or before `::new`
  * in `instanceof` or a cast expression
  * an outer type in an inner type expression

[applicable]: #applicable
[applicability]: #applicable
[nullness-applicable]: #applicable
<a name="applicable">

  a **nullness-applicable** [type usage]: as defined at
  [`@Nullable`](https://jspecify.dev/docs/api/org/jspecify/annotations/Nullable.html#applicability)

[base type]: #base-type
[base types]: #base-type
<a name="base type">

  a **base type**: a compile-time type as seen by the Java compiler, without any additional metadata provided by type-use annotations or otherwise tracked by a [nullness analyzer]. Warning: not to be confused with [root type].

[augmented type]: #augmented
[augmented]: #augmented
<a name="augmented">

  an **augmented type**: a [base type] plus a [nullness] corresponding to each of
  its [type components] including itself. Every [type usage] and non-void
  [expression] has a well-defined augmented type. A core function of a
  JSpecify-conformant [nullness analyzer] is to treat augmented types _as though_
  they were _bona fide_ types.

[type projection]: #projection
[projected type]: #projection
[projected]: #projection
[unprojected]: #projection
<a name="projection">

  a **type projection** or **projected type**: either a nullable projection or non-null projection, explained below. In both cases, projection is idempotent: it does not matter whether the [type argument] to `T` _already_ included `null`. These have no precedent in the realm of [base types].

  the **nullable projection** of a [type variable] `T`: a type including all the values of `T` *and* the special value `null` ("T union null"). It doesn't matter whether `T` already included `null` or not. (For consistency we _can_ equally well view `@Nullable String` as the "nullable projection" of `String`; it's just not necessary to.)

  **Non-null projection** of a [type variable] `T`: a type including all the values of type `T` _except_ `null` ("T minus null"). It doesn't matter whether `T` already included `null` or not.

  **Null-marked context**: as defined at [`@NullMarked`](https://jspecify.dev/docs/api/org/jspecify/annotations/NullMarked.html)

[design FAQ]: nullness-design-faq
[null pollution]: null-pollution

[type context]: type-usages
[type usage]: type-usages
[root type]: type-usages#root-type
[static type]: type-usages#static-type
[type components]: type-usages#type-component

[expression]: https://docs.google.com/document/d/1nbTnJ0-HubLnQPKSjK5CDZyoe6Al64vdlkoJxaYX9XY/preview?resourcekey=0-ADjPZnp8LN3dRX_ptjlagw&tab=t.0#bookmark=kix.2r97mw74ac6r
[from-type]: https://docs.google.com/document/d/1nbTnJ0-HubLnQPKSjK5CDZyoe6Al64vdlkoJxaYX9XY/preview?resourcekey=0-ADjPZnp8LN3dRX_ptjlagw&tab=t.0#bookmark=id.j0idlshiyerk
[to-type]: https://docs.google.com/document/d/1nbTnJ0-HubLnQPKSjK5CDZyoe6Al64vdlkoJxaYX9XY/preview?resourcekey=0-ADjPZnp8LN3dRX_ptjlagw&tab=t.0#bookmark=id.j0idlshiyerk
[type argument]: https://docs.google.com/document/d/1nbTnJ0-HubLnQPKSjK5CDZyoe6Al64vdlkoJxaYX9XY/preview?resourcekey=0-ADjPZnp8LN3dRX_ptjlagw&tab=t.0#bookmark=kix.mx58z73yvlar
[type variable]: https://docs.google.com/document/d/1nbTnJ0-HubLnQPKSjK5CDZyoe6Al64vdlkoJxaYX9XY/preview?resourcekey=0-ADjPZnp8LN3dRX_ptjlagw&tab=t.0#bookmark=id.uxek2gfsybvo
[value]: https://docs.google.com/document/d/1nbTnJ0-HubLnQPKSjK5CDZyoe6Al64vdlkoJxaYX9XY/preview?resourcekey=0-ADjPZnp8LN3dRX_ptjlagw&tab=t.0#bookmark=id.cooan0c91qr5
[reference]: https://docs.google.com/document/d/1nbTnJ0-HubLnQPKSjK5CDZyoe6Al64vdlkoJxaYX9XY/preview?resourcekey=0-ADjPZnp8LN3dRX_ptjlagw&tab=t.0#bookmark=id.ie2i1wb03g8u