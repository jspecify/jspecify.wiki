*(Unreviewed draft by @kevinb9n. Work in progress.)*

This page describes type usages in the manner adopted by the JSpecify project. This information conforms to the definitions of the [Java Language Specification](https://docs.oracle.com/javase/specs/jls/se19/html/jls-4.html#jls-4.11) in spirit, but not always in exact detail. Discrepancies are likely intentional; sometimes the terminological needs of static analysis differ a bit from those of a language specification.

Type usages are incredibly important to JSpecify, since they're exactly what can be nullable or non-null.

## Static types

Wherever a program uses a *value* (like `42`, or a reference to the object `"foo"`) in some way, there is always a known **static type**. This static type serves to *constrain* which values are acceptable. It might be visible explicitly in the source code, or just determined by the compiler, but either way it is fully known at compile time.

No value will "get through" that point in the code unless it conforms to that static type. In most cases the static type performs this gatekeeping role directly; in other cases, like where a class specifies its supertypes, it's information captured to support the same purpose in a more indirect way.

Static types come in three kinds:

* the implicit type of each non-void expression
* the implicit expected type of each expression *context* (anything that *contains* an expression)
* **type usages** (which are *usually* explicit)

In this example:

```java
boolean isEmpty() {
  return size == 0;
}
```

These three kinds (in order) are seen as:

* the type of the expression `size == 0` (`boolean`)
* the type expected by the `return` statement (`boolean` or `Boolean`)
* the return type in the method declaration (`boolean`)

But what is that third kind?

## Type usages

Informally, type usages are "the places where a type is used as a variable type, return types, type argument, argument to `instanceof`... *and so forth*". *Roughly,* they are the appearances of static types that are _explicit_... or, well, at least _could have_ been explicit. For example, in `var s = "";` and `class Foo {}`, we have type usages of `String` and `Object`, despite that `String s` and `extends Object` weren't written explicitly... because they could've been.

That serves to give you the general idea, and browsing the full list below may help. Alas, a "dictionary definition" of type usage is hard to come by and would be more confusing than helpful.

Type usages are easily confused with *class usages*, such as import statements; more on these at the bottom of this page.

### Kinds of type usages

Every type usage appears either directly in a *type context* (like a method's return type), or as a *type component* of some other type (which itself sits in a type context).

#### In a type context

Just as an "expression context" is a place where an expression appears, a "type context" is a place where a type can appear. Anything that sits in a type context is a type usage. The kinds of type contexts are listed next.

##### In signatures / APIs

The type of a...

* **field** declaration (for an enum constant, this is implicit)
* **method return type** (if it's not void)
* **parameter**, in a method or constructor (treating `...` as `[]`)
* **record component** (since it serves as all of the above at once)
* **supertype** in a class declaration (if none given, is implicitly `Object`)
* **thrown exception** (i.e., after `throws` in the signature)
* **upper bound** in a type parameter declaration (implicitly `Object`)
* receiver parameter (rare)

##### In implementation code (expressions and statements)

The type...

* of a **variable** declaration (local variable, exception parameter, lambda parameter, or pattern variable)
* in a **cast** or **`instanceof`** expression
* after **`new`** or before `::new` (class to instantiate, supertype for an anonymous class, or array type
* of a **type argument** supplied to a generic method invocation or class instance creation expression (e.g., in `Lists.<String>of()`; but usually implicit)
* in an **unbound** method reference (e.g. using `String::toUpperCase` in a context expecting `Function<String, String>`)

#### As type components

A type usage may also be a *type component* within some *compound type*, which itself sits (directly or indirectly) in a type context.

| Kind of compound type | Example | Has these direct type components | Example |
| --- | --- | --- | --- |
| array type | `String[][]` | its **component type** | `String[]` |
| parameterized type | `Map<K, ? extends Number>` | each non-wildcard **type argument** or wildcard **bound** | `K`, `Number` |
| inner type | `Foo<Bar>.Qux` | its **outer type** | `Foo<Bar>` |

Lastly, every type is a type component of itself.

Every type has a built-in tree structure. A type that is not compound is a *simple type*, represented as a (possibly name-qualified) single token. But there's no meaningful difference between a simple type and a compound type; just whether its tree depth is one or greater than one.

A type component is always a *complete* type: the components of `String[]` are not `String` and `[]`; they are `String` and `String[]`. Likewise, the type components of the inner type `Foo<Bar>.Qux` are `Bar`, `Foo<Bar>`, and `Foo<Bar>.Qux`; `Qux` by itself is not among them.

Footnotes:

* The kinds of compound types are not disjoint: a type can be both a parameterized type and an inner type at the same time.
* Because `Entry` is a *static* nested class, not an "inner class", it's fitting to treat `Map.Entry<Foo, Bar>` as a case of simple name-qualification rather than an inner type. Alas, it must be annotated like an inner type expression nonetheless: `Map.@Nullable Entry<Foo, Bar>`, not `@Nullable Map.Entry<Foo, Bar>`.
* We're glossing over intersection types, which are non-denotable and weird.

## NOT type usages

### Class usages

Declaring a class automatically defines a type. That type can then have type usages of the above kinds (even if, like `System`, it would rather not!). But the class can also be used *as just a class*. The common examples are:

* in an `import` statement
* qualifying a *static* member access
* the class name in a constructor declaration
* after the `@` sign in an annotation

#### Distinguishing type usages from class usages

Yet another thing that is difficult to define precisely. We have guidelines:

* If a compound type can be used, it's probably a type usage (but, `String[].class`?)
* If a compound type can't be used, it's probably a class usage (but, thrown/caught exception?)
* If a non-instantiable class like `System` would be unexpected here, it's probably a type usage (but, qualified `.this`/`.super`?)
* If it still makes sense, it's probably a class usage
* If a primitive type can be used, it's probably a type usage (but `int.class`?)
* If the class's super/subclasses are irrelevant in this context, it's probably a class usage

### Other `TYPE_USE` annotation targets

If an annotation is marked with `@Target(TYPE_USE)`, Java permits attaching it to any kind of type usage listed above.

But it also lets it be used on several other kinds of program elements that are *not* type usages:

* On a **class or type parameter** declaration. This declaration doesn't use a type; it *defines* one. Any annotation that wants to be usable there *should* list (the confusingly named) `TYPE` and/or `TYPE_PARAMETER` among its targets. If it does not, JSpecify considers it to be meaningless in such positions.
* On a **wildcard**. Not a type usage (any *bounds* of the wildcard are).
* On a **constructor** declaration. This is a *class usage* at best. But a constructor doesn't have a "return type"; that type gets assembled using type arguments determined at the caller's side (which, accordingly, *is* a type usage).
* Before `var` in a **lambda expression parameter type**. In this case, it *is* a type usage, but a fully implicit one. There are *many* other examples of implicit type usages, and not one of them accepts a type-use annotation. Of course, if a type *is* specified instead of `var` then this is fine.

Footnote: [JLS](https://docs.oracle.com/javase/specs/jls/se19/html/jls-4.html#jls-4.11) describes certain constructs as "denoting the use of a type", but neither explains what the phrase means nor uses it again. These are: unbounded wildcards, constructor declarations, and the `...` in a varargs parameter declaration. The first two are excluded above, and we address the third case differently, by considering *`<type>`* `...` to be an implicit type usage of *`<type>`* `[]`.
