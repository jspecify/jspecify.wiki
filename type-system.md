## The type system model

*(Unreviewed thoughts of @kevinb9n. Work in progress.)*

Understanding the [basic model](basic-model) should be enough to handle most situations. But at some point it might fall short, or you might crave a deeper understanding of "how to think like an analyzer".

It's now time to understand the Jspecify **type system**!

### What's a type system?

To really understand a type system probably requires passing at least one full graduate-level course in type theory. We don't have time for that! And our goal isn't to jump five levels deeper than the basic model, just one.

Fortunately, there's a simplified understanding that should serve us just fine here. A type system specifies:

* How to produce a set of types for a program context (based on user code).
* A set of calculations over those types. Most importantly, a *type conversion* is a rule that permits one type to be given somewhere a different type was expected.

Of course, Java itself defines a type system, spelled out in detail in [the Java Language Specification (JLS)](https://docs.oracle.com/javase/specs/jls/se19/html/jls-4.html).

### Annotations are not really part of the type

Java‘s type system ignores our annotations! When you write `@Nullable String`, the only type it recognizes is just `String` (of ambiguous nullness as always). It permits type-use annotations to "ride along with" type usages, but does not consider them to be *part* of the base type. We call the type as `javac` sees it a **base type**.

Part of the special function of a **nullness analyzer** is to interpret `String` and `@Nullable String` (for example) as *though* they are properly distinct types. We call a base type together with its nullness indicator (usually, "nullable" or "non-null") an **augmented type**.

### Notation

Augmented types are indicated in prose using a shorthand, combining a base type with a symbol representing a nullness indicator. ([Why?](https://bit.ly/3ppb8ZC))

* `String!` represents the non-null form of the base type `String`: a reference to an actual string object. This might be expressed in Java code as `@NonNull String`, or, within null-marked code, as just `String`.
* `String?` represents the nullable form of the base type `String`: a "string-or-null". This is usually expressed in Java code as `@Nullable String`.
* `String*` represents the unspecified form, as we would find in fully unannotated code. This is included here to round out the set; a proper explanation of unspecified nullness is in the [User Guide](http://jspecify.org/docs/user-guide).
* A type variable with no suffix, like `T`, has [parametric nullness](https://jspecify.dev/docs/api/org/jspecify/nullness/NullMarked.html#special-cases). Any suffix above would indicate a projection of the type variable (see below).

For a parameterized type, the suffix appears immediately after the class name (`Foo!<Bar?>`) rather than after the entire type (`Foo<Bar?>!`). For a more complex example: the type of a nullable array containing non-null arrays, in turn containing strings of unspecified nullness, would be written `String*[]![]?`. 

### JSpecify simulates a null-aware type system

Recall that Java defines that `null` is automatically a member of every reference type. This is a bit like a "union type", but unlike most union types, it's treated leniently:

* You can freely assign `null` to it (as if it's nullable)
* Yet you can freely deference it as well (as if it's non-null)

This is, of course, exactly why we get `NullPointerException`s at runtime!

What JSpecify does is to *simulate* a modified type system where *that doesn't happen*. That is, in our type system, "`String` means `String`" and does *not* include `null` (we write it in prose like `String!` to emphasize this fact). When you *want* `null` to be included, you write `@Nullable String`, which forms a **union type** between `String!` and the null type. And this time it is a *regular, strict* union type:

* You can only assign `null` to it if it's nullable
* You can only dereference it if it's non-null

This is where the magic happens.

### Subtyping

Because `String?` is a union type between `String!` and the null type (which remains, itself, non-denotable), this also means that `String!` is a *subtype* of `String?`. In general, for any scenario where the Java Language Specification checks for subtyping, this extended definition applies. For example, array covariance respects it: `Foo![]` is a subtype of `Foo?[]`. Generics are still invariant, so `List!<Foo!>` is not a subtype of `List!<Foo?>`, but it is a subtype of `List!<? extends Foo?>`. (It is unfortunate that the `?` symbol is used in two different ways in that last example type, but it should be easy to tell them apart.)

This makes `Object?` the new "top type" of the hierarchy: the common supertype of every reference type. One consequence is that `List<? extends Object>` no longer means "any list": it now excludes lists with null elements, whereas `List<?>` includes them.
