This page describes type usages in the manner adopted by the JSpecify project. This material conforms to the definitions of the [Java Language Specification](https://docs.oracle.com/javase/specs/jls/se19/html/jls-4.html#jls-4.11) in spirit, but not always in exact detail. Discrepancies are likely intentional; sometimes the terminological needs of static analysis differ a bit from those of a language specification.

## The short answer

Informally, a **type usage** is the appearance of a Java type as a variable type, return type, type argument, supertype after `extends`, the type in an `instanceof` or cast expression... *etc.*

The "etc." makes this an informal definition, but it's hard to do much better. A more thorough list is below.

<a name="static-type">

## But first: static types

Wherever a program uses a **value** (like `42`, or a reference to the object `"foo"`) in some way, there is always a known **static type**. This static type serves to *constrain* which values are acceptable. It might be visible explicitly in the source code, or just **implicit** and determined by the compiler, but either way it is fully known at compile time.

No value will "get through" that point in the code unless it conforms to that static type. In most cases the static type performs this gatekeeping role directly. In other cases, like where a class specifies its supertypes, this supports that same purpose but more indirectly.

<!-- TODO(cpovirk): Should we mention erasure as a way for wrongly typed values to "get through?" For example, an `Optional<String>` could have a `value` field that actually contains an Integer at runtime. -->

Static types come in three kinds:

1. the *implicit* type of each non-void expression
2. the *implicit* expected-type of each expression *context* (anything that *contains* an expression)
3. **type usages** (*usually* explicit)

<!-- TODO(cpovirk): How about cases like checking an override (which is covered by "type usages") against the static type of "the supermethod's type adapted to the type arguments?" For example, we could have `class StringList implements List<String> { @Override public NotAString get(int i) { ... } }`. In that, there would seem to be "a static type" `String` that the compiler compares to the type usage `NotAString`. And maybe there are other non-type usage, non-expression static types like this? -->

In this example:

```java
@Override Boolean test(Collection<?> c) { return c.size() == 0; }
```

All three kinds can be seen (respectively):

1. the type of the expression `c.size() == 0` (`boolean`)
2. the type the `return` statement expects for its argument (`Boolean`)
3. the return type in the method declaration (`Boolean`)

So... what is kind 3?

## Type usages

Still speaking roughly, a type usage is any _explicit_ static type... or, at least one that _could have_ been explicit. For example, in `var s = "";` and `class Foo {}`, we have type usages of `String` and `Object`, despite that `String s` and `extends Object` weren't written explicitly... because they could've been. (Of course, being implicit, they are not *annotatable*, but they're still there.)

That plus browsing the full list below should give you the right idea. Unfortunately, a *dictionary definition* of the term is hard to give, and would be more confusing than helpful.

Type usages are easily confused with *class usages*, such as import statements; discussed later.

## Kinds of type usages

Every type usage appears either directly in a *type context* (like a particular method's return type), or as a *type component* of some other type (itself sitting somewhere within a type context).

<a name="type-context">

### In a type context

Just as an "expression context" is a "slot" where an expression does, a **type context** is a place where a type can appear. Anything that sits in a type context is a type usage. We'll now list all the kinds of type contexts.

#### In signatures / APIs

The type of a...

* **field** declaration (for an enum constant, this is implicit)
* **method return type** (if the method isn't void)
* **parameter**, in a method or constructor (treating `...` as `[]`)
* **record component** (since it serves as all of the above at once)
* **supertype** in a class declaration (by default, `Object`)
* **thrown exception** (i.e., after `throws` in the signature)
* **upper bound** in a type parameter declaration (by default, `Object`)
* **["receiver parameter"]** (very rare)

#### In implementation code (statements and expressions)

(**Implementation code** is made up of statements and expressions. The units of implementation code are: a method body, constructor body, or initializer (static, instance, or field). Local classes are excluded, except the parts that themselves meet this definition.)

The type...

* of a **variable** declaration (local variable (including pattern variable and resource variable), exception parameter, or lambda parameter)
* in a **cast** or **`instanceof`** expression
* after **`new`** or before `::new` (class to instantiate, supertype for an anonymous class, or array type)
* of a **type argument** supplied to a generic method invocation or class instance creation expression (e.g., in `Lists.<String>of()`, but usually implicit)
* in an **unbound** method reference to an instance method (e.g. `String::toUpperCase` used as a `Function<String, String>`)

<!-- TODO(cpovirk): The method of "`Function<String, String>`" threw me a little here: In our terms, it's a "static type" but not a "type usage," right? So the type usage is "`String`," which might of course also be a more complex type like `Supplier<String>`—or plain `Supplier`, in which case `Supplier<String>` is inferred (which might be worth a mention, since we mention inferred types elsewhere?). Anyway, that's why we're talking only about unbound references to instance methods. -->

<!-- TODO(cpovirk): And what about type arguments to method references, like in `foo::<String>get`, including constructor references? -->

Footnote: note that the parameter list of a lambda expression is not considered a "signature" or "API" as above.

<a name="type-component">

### As type components

A type usage may also be a **type component**. Type components can appear within some **compound type**, which itself sits (directly or indirectly) in a type context.

<!-- TODO(cpovirk): Hmm, "A type usage may also be a type component" suggests that some are not. But I think _all_ are, in which case the point is only that some do not sit directly in type contexts. I can try to make an edit but want to see if I'm resolving this apparent conflict in the right direction. -->

| Kind of compound type | Example | Has these direct type components | Example |
| --- | --- | --- | --- |
| array type | `String[][]` | its **component type** | `String[]` |
| parameterized type | `Map<K, ? extends Number>` | each non-wildcard **type argument** or wildcard **bound** | `K`, `Number` |
| inner type | `Foo<Bar>.Qux` | its **outer type** | `Foo<Bar>` |

Lastly, every type is a type component of itself.

Footnote: we're glossing over intersection types, which are complicated and confusing (and non-denotable anyway).

Footnote: The kinds of compound types listed are not disjoint: a type can have type parameters and be an inner type at the same time.

#### Type structure

Every type, thereby, has a built-in tree structure.

A type component is always a *complete* type: the components of `String[]` are not `String` and `[]`; they are `String` and `String[]`. Likewise, the type components of the inner type `Foo<Bar>.Qux` are `Bar`, `Foo<Bar>`, and `Foo<Bar>.Qux`; `Qux` by itself is not among them.

<a name="root-type">

We use the term **root type** to refer to an "entire" type that sits directly in a type *context*, and is *not* being used a type component of any type other than itself. For example, in `public List<String[]> foo();`, type usages of `String` and `String[]` are present, but only `List<String[]>` itself is the root type.

<!-- TODO(cpovirk): There are 2 conditions here: "sits directly in a type context" and "is not being used as a type component of...." I think that either both conditions hold or neither does, but the phrasing suggests that it would be possible that sometimes only one holds (and that we're defining the term to cover only the cases in which both hold). If I have that right, I'd suggest defining it with one of those conditions and then throwing in "another way to put that" or "a consequence of that" similar.)

A type that is not compound is a **simple type**. It's represented as a single token (possibly name-qualified). But there's no meaningful difference between a simple type and a compound type; just whether its tree depth is one, or greater than one.

<!-- TODO(cpovirk): Is `Foo<?>` a simple type? I would think so, but it's not what I'd think of as a "single token" (not that we've defined "token" AFAIK). -->

Footnote: Because `Map.Entry` is a *static* nested class, not an "inner class", the `Map` in `Map.Entry<Foo, Bar>` is not a type component; it's covered in the next section on class usages.

## NOT type usages

### Class usages

Declaring a class automatically defines a type. That type can then have type usages of the above kinds (even if, like `System`, it would rather not!). But the class can also have **class usages**, where it is used *as just a class*. The common examples are:

* in an `import` statement
* qualifying a *static* member access
* the class name in a constructor declaration
* after the `@` sign in an annotation

These aren't type usages, and accordingly can't have type-use annotations.

#### Distinguishing type usages from class usages

Again, tough to define precisely! We have only guidelines:

| If... | it's probably... | but what about... |
| --- | --- | --- |
| a compound type is allowed | a type usage | `String[].class`? |
| a compound type is not allowed | a class usage | thrown/caught exception? |
| a non-instantiable class is unexpected | a type usage | qualified `.this`/`.super`? |
| a non-instantiable class is fine | a class usage | ? |
| a primitive type is allowed | a type usage | `int.class`? |
| super/subtypes seem irrelevant | a class usage | ? |

### Other `TYPE_USE` annotation targets

If an annotation is marked with `@Target(TYPE_USE)`, Java permits attaching it to any kind of type usage listed above.

But it also lets it be used on several other kinds of program elements that are *not* type usages:

* On a **class or type parameter** declaration. But this declaration doesn't use a type; it *defines* one. When JSpecify defines an annotation to be used in one of those locations, it will list `TYPE_PARAMETER` and/or (the confusingly named) `TYPE` among its targets. (And JSpecify probably will define separate annotations for those locations than the ones it uses for type usages.)
* On a **wildcard**. Not a type usage (any *bounds* of the wildcard are).
* On a **constructor** declaration. This is a *class usage*. It is not a type usage, since a constructor doesn't have a "return type"; that type gets assembled using type arguments determined at the caller's side (which, accordingly, *does* constitute a type usage).

Footnote: [JLS](https://docs.oracle.com/javase/specs/jls/se19/html/jls-4.html#jls-4.11) describes certain constructs as "denoting the use of a type", but neither explains what the phrase means nor uses it again. These are: unbounded wildcards, constructor declarations, and the `...` in a varargs parameter declaration. The first two are excluded above, and we address the third case differently, by considering *`<type>`* `...` to be an implicit type usage of *`<type>`* `[]`.

Footnote: one more location where type-use annotations have been permitted is [considered a bug](https://bugs.openjdk.org/browse/JDK-8295807).

<a name="jspecify">

## Type usages and JSpecify nullness

Not all type usages are considered applicable to nullness annotation. The following are all excluded.

### Intrinsically non-null type contexts

* a supertype in a class declaration
* an `enum` constant declaration
* an exception type (named after `throws` or `catch`, or the expression after `throw`)
* the type after `new` or before `::new`
* the type in `instanceof` or a cast expression

### Intrinsically non-null type components

* any usage of a value type (today, only the 8 primitive types)
* the outer type of an inner type

Footnote: yes, a cast expression does accept and produce nullable expressions at runtime. But that's just its universal behavior; it doesn't depend on the *type* expressing that nullability.

### Inapplicable for other reasons

* the root type (entire type) of a **local variable**
* *any* type component of a ["receiver parameter"] type (rare)


*Page content endorsed by: @kevinb9n (author),*

["receiver parameter"]: https://docs.oracle.com/javase/specs/jls/se19/html/jls-8.html#jls-ReceiverParameter