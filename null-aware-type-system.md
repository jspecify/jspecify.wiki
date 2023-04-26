For most users we hope that understanding the [basic model](nullness-basic-model) will be enough to handle most situations. But at some point it might fall short, or you might crave a deeper understanding of how to "think like an analyzer".

It will help to think of the annotations as creating a null-aware **type system**.

## What's a type system?

To really understand a type system probably requires passing at least one graduate-level course in type theory. We don't have time for that! And our goal isn't to jump five levels deeper than the basic model, just one.

Fortunately, there's a simplified understanding that should serve us well enough. A type system:

* Decides, based on the user's code, what types exist. For example, if user code says `class Foo {}`, the Java type system can create types like `Foo`, `Foo[]`, `List<Foo>`, etc.
* Defines a set of calculations over those types. Most importantly, a *type conversion* is a rule that permits one type to be given somewhere a different type was expected.

Java's compile-time type system is spelled out in gory detail in [JLS 4](https://docs.oracle.com/javase/specs/jls/se19/html/jls-4.html) and [JLS 5](https://docs.oracle.com/javase/specs/jls/se19/html/jls-5.html).

## "Type-use" annotations are not *part* of the type

Java‘s type system ignores our annotations!

When you write `@Nullable String`, the only type it recognizes is just `String` (of ambiguous nullness, as always). It permits type-use annotations to "ride along with" type usages, in a sidecar, but it in no way treats them as a real part of the type. We call the type as `javac` sees it (without annotations) a **base type**.

Part of the special function of a **nullness analyzer** is to interpret `String` and `@Nullable String` (for example) as *though* they are properly distinct types. We call a base type together with information about its nullness an **augmented type**.

## Java's type system is null-oblivious

Java says that `null` is automatically a member of every reference type. You might write just `Object`, but what you really get is a union type of `Object` and the null type. And unlike most union types, it's treated leniently:

* You can freely assign `null` to it (as if it's nullable)
* Yet you can freely deference it as well (as if it's non-null)

Of course, this compile-time leniency is precisely why we get `NullPointerException`s at runtime.

## JSpecify *simulates* a null-aware type system

What JSpecify does is to *simulate* a modified type system where *that doesn't happen*.

That is, in our type system, we *don't* automatically graft `null` onto every reference type. `String` means *an actual string* (we notate it in prose like `String!` to emphasize this fact). When you *want* `null` to be included, you write `@Nullable String`, which forms a *proper* union type between `String!` and the null type. In prose we write `String?` for this type.

What do you mean this union type is "proper"?

We mean:

* You can only assign `null` to it if it's nullable
* You can only dereference it if it's non-null

(Or, you *can*, but you'll have to suppress a warning!)

This is how a union type is supposed to work in a strongly-typed language like Java.

### Subtyping

(Note: see [notation](notation#shorthand) for a short overview of the shorthand type notation used here. In brief, `String?` means `@Nullable String` and `String!` means "either `@NonNull String`, or `String`-in-a-null-marked-context".)

Because `String?` is a union type between `String!` and the null type (which remains, itself, non-denotable), this also means that `String!` is a *subtype* of `String?`. In general, for any scenario where JLS specifies a subtyping check should happen, we apply our extended definition as well.

For example, array covariance respects it: because Java says `String[]` is a subtype of `Object[]`, we add that `String![]` is a subtype of `String?[]`. And this makes *no more or less sense* than the fact that `Long[]` is a subtype of `Number[]`.

Generics are still invariant, so `List!<Foo!>` is not a subtype of `List!<Foo?>`, but it is a subtype of `List!<? extends Foo?>`. (It is unfortunate that the `?` symbol is used in two different ways in that last example type, but it should be easy to tell them apart.)

This makes `Object?` the new "top type" of the hierarchy: the common supertype of every reference type. One consequence is that `List<? extends Object>` no longer means "any list": it now excludes lists with null elements. (The proper way to say "any list" is `List<?>`.)

## So what?

Java's generic type system is challenging enough to make sense of as it is, and at times it feels like jamming nullness information in as well makes it that much worse. But, if you learn to think of `@Nullable` and `@NonNull` as *if* they are part of the type they precede, and remember that `@NonNull Foo` is always a subtype of `@Nullable` Foo, it should help. For example, this is why if you want your type parameter to accept only non-null types you write

```java
// in null-marked context

class MyType<T extends Base>
```

But to allow nullable types as well,

```java
// in null-marked context

class MyType<T extends @Nullable Base>
```
