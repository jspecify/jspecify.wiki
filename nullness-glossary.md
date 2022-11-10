These are ordered conceptually rather than lexically.

[null]: #null
<a name="null">

  **`null`**: _(noun)_ the special value represented by the `null` literal.
  Typically called "the null reference", even though it really represents the
  *lack* of a reference. Used as a noun, it should conventionally appear in code
  font.

  a **null** expression: _(adj.)_ one that evaluates to `null`. For this usage,
  code font is not required (but not wrong). An example containing both forms of
  the word: "A method that doesn't accept null arguments typically throws an
  exception if you pass `null` anyway."

[nullness analyzer]: #nullness-analyzer
<a name="nullness-analyzer">

  a **nullness analyzer**: an analysis program that tries to prevent null
  values from being dereferenced at runtime.

<a name="nullness">
<a name="non-null">
<a name="nullable">
<a name="unspecified">
<a name="unspecified-nullness">
<a name="parametric-nullness">

  **nullness**: (discouraged: nullability, nullity) The broad _topic_ concerning
  which expressions in a program might evaluate to `null`. "Nullity" is another
  fine word, just not the one we use. "Nullability" would be a little too
  suggestive of being a binary condition, which it is not (for us), as will be
  explained below.

  the **nullness** of a [static type]: which exactly-one of the following four
  classifications applies to it, typically derived from the presence/absence of
  annotations in the source code:

  1. a **non-null** type: one that excludes `null` (`null` is not in the value
  set; though, in practice, [null pollution] might have occurred).
  1. a **nullable** type: one that includes null (`null` is in the value set;
  though, in practice, it might never actually happen).
  1. a type with **unspecified nullness**: one for which nullness information is
  unavailable. One of the other three nullnesses can always be assigned to this
  usage; it just _hasn't been_ yet, and we don't know which it will be. This is
  the default nullness for [nullness-applicable] type usages in unannotated code.
  (Why such usages aren't considered nullable is discussed in the [design FAQ].)
  1. a type with **parametric nullness**: a type variable that *might* ultimately
  be substituted with a nullable type argument. This is any *unprojected* usage
  of a type variable that is _not_ non-null-bounded. For example, in `Set<E
  extends @Nullable Object>`, the `E` in `boolean add(E e)` has parametric
  nullness. **Warning:** not to be confused with parametric type (which is a
  necessary but not sufficient condition for parametric nullness).

Behavior:

| **nullness**     | as a **from-type**, includes `null`?<br>(if no, dereferencing is safe) | as a **to-type**, includes `null`<br>(if yes, assigning `null` is safe) |
| ---------------- | -------------------------- | --------------------------- |
|    non-null      |    no                      |    no                       |
|    unspecified*  |    no                      |    yes                      |
|    parametric    |    yes                     |    no                       |
|    nullable      |    yes                     |    yes                      |

\* assuming lenient interpretation, as should be common

<a name="more-nullable">
<a name="less-nullable">
<a name="most-nullable">
<a name="least-nullable">

  **more/less nullable nullable**: the four nullness indicators _can_ be ordered
  in a useful way: the order shown in the table above. These phrases refer to that
  order. (Note that there is no order that would make _both_ columns above
  monotonic, so to get this ordering we treat the "from-type" behavior as a
  higher-order bit.)

<a name="nullness-of-tv">

  The **nullness** of a type variable: which exactly-one of the following four
  classifications applies to the type variable:

  1. **non-null-bounded**
  1. **unspecified-bounded**
  1. **parametric-bounded**
  1. **nullable-bounded**

  This classification depends only on the [least-nullable] of the type variable's
  upper bounds: if that bound is non-null, then the type variable is
  "non-null-bounded", and so forth.

an **instrinsically non-null** type usage: a [type usage] for which a null value
is linguistically impossible, so null pollution cannot happen. In this position,
a nullness annotation cannot communicate usable information. These are listed
here (TODO). Antonym: a **potentially-nullable** type usage.

a **nullness-applicable** type usage: as defined by
[`@Nullable`](http://https://jspecify.dev/docs/api/org/jspecify/nullness/Nullable.html#applicability)

a **non-null** expression: an expression whose static type, as determined by a
JSpecify-conformant analyzer, is non-null. In theory, this would equate to "an
expression that cannot evaluate to `null`". In practice, being a "non-null
expression" is neither necessary (because some cases of non-nullness can't be
statically recognized) nor sufficient (because [null pollution] happens) for
that condition.

a **base type**: a compile-time type as seen by the Java compiler, without any
additional metadata provided by type-use annotations or otherwise tracked by an
analyzer. Warning: not to be confused with [root type].

an **augmented type**: a [base type] plus a [nullness] corresponding to each of
its [type components] including itself. Every [type usage] and non-void
expression has a well-defined augmented type. A core function of a
JSpecify-conformant [nullness analyzer] is to treat augmented types _as though_
they were _bona fide_ types.

a **type projection** or **projected type**: either a nullable projection or
non-null projection, explained below. In both cases, projection is idempotent:
it does not matter whether the type argument to `T` _already_ included `null`.
(Currently, these have no precedent in the realm of base types, because base
types are opaque. However, Project Valhalla will likely introduce the concept of
a "reference projection".)

the **nullable projection** of a [type variable] `T`: a type whose values may be
either those of `T` or the value `null` ("T union null"). (For consistency we
_can_ equally well view `@Nullable String` as the nullable projection of
`String`; it's just less often necessary to think of it as such.)

**Non-null projection** of a [type variable] `T`: The type whose values may be any
value of type `T` _except_ `null` ("T minus null").

**Null-marked context**: as defined by
[`@NullMarked`](http://https://jspecify.dev/docs/api/org/jspecify/nullness/NullMarked.html)

*Page content endorsed by: @kevinb9n (author),*

[design FAQ]: nullness-design-faq
[null pollution]: null-pollution
[root type]: type-usages#root-type
[static type]: type-usages#static-type
[type components]: type-usages#type-component
[type usage]: type-usages
[type variable]: java-glossary#type-variable
