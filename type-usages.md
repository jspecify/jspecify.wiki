This page describes type usages in the manner adopted by the JSpecify project. This material conforms to the definitions of the [Java Language Specification](https://docs.oracle.com/javase/specs/jls/se19/html/jls-4.html#jls-4.11) in spirit, but not always in exact detail. Discrepancies are likely intentional; sometimes the terminological needs of static analysis differ a bit from those of a language specification.

## The short answer

Informally, a **type usage** is the appearance of a Java type as a variable type, return type, type argument, supertype after `extends`, the type in an `instanceof` or cast expression... *etc.*

Anywhere an annotation type defined as `@Target(TYPE_USE)` is allowed to go is *probably* a type usage, but there are a few exceptions (below).

This is a hopelessly informal definition, but it's hard to do much better. A more thorough list of examples will help, and we'll get to that soon. But first:

<a name="static-type">

## Static types

Wherever a program uses a **value** (like `42`, or a reference to the object `"foo"`) in some way, there is always a known **static type**. This static type serves to constrain which values are acceptable. It might be **explicit** in the source code, or **implicit** and determined by the compiler, but either way it is deterministic at compile time.

No value will "get through" that point in the code unless it conforms to that static type (ignoring [heap pollution](https://docs.oracle.com/javase/tutorial/java/generics/nonReifiableVarargsType.html#heap_pollution)). In most cases the static type performs this gatekeeping role directly; in other cases, like when a class declaration specifies its superclass, it supports the same purpose more indirectly.

Static types come primarily in three kinds:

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

Still speaking roughly, a type usage is any _explicit_ static type... or, at least one that _could have_ been explicit. For example, in `var s = "";` and in `class Foo {}` we have type usages of `String` and `Object`, even though `String s` and `extends Object` don't appear explicitly... because they could have.

That plus browsing the full list below should give you the right idea. Unfortunately, a *dictionary definition* of the term is hard to give, and would be more confusing than helpful.

Type usages are easily confused with *class usages*, such as import statements; discussed later.

## Kinds of type usages

Every type usage appears either directly in a *type context* (like a particular method's return type), or as a *type component* of some other type (which itself sits at some depth within a type context). (Though, again, sometimes they are implicit.)

<a name="type-context">

### In a type context

Just as an "expression context" is a "slot" that an expression fills in, a **type context** is a place where a type usage can appear. Anything that sits in a type context is a type usage. We'll now list all the kinds of type contexts (as of Java 19).

#### In signatures / APIs

The type of a...

* **field** declaration (for an enum constant, this is implicit)
* **method return type** (if the method isn't void)
* **parameter**, in a method or constructor (treating `...` as `[]`)
* **record component** (since it serves as all of the above at once)
* **supertype** in a class declaration (by default, `Object`)
* **thrown exception** (i.e., after `throws` in a signature)
* **upper bound** in a type parameter declaration (by default, `Object`)
* **[receiver parameter]** (very rare)

#### In implementation code (statements and expressions)

**Implementation code** is the contents of a method body, constructor body, or initializer (static, instance, or field). Local classes are excluded, except the parts that themselves meet this definition. Implementation code is made up of statements and expressions, and all statements and expressions appear within implementation code.

The type...

* of a **variable** declaration (local variable (including pattern variable and resource variable), exception parameter, or lambda parameter)
* in a **cast** or **`instanceof`** expression
* after **`new`** or before `::new` (class or array type to instantiate, or supertype for an anonymous class)
* of a **type argument** supplied to a generic method invocation or class instance creation expression (e.g., in `Lists.<String>of()`, but usually implicit), including via member reference
* in an **unbound method reference** to an instance method (e.g. the `String` in `String::toUpperCase`)

Footnote: the parameter list of a lambda expression is not considered a "signature" or "API" as above.

<a name="type-component">

### As type components

Another kind of type usage is as a **type component** within some broader **compound type** (which in turn sits, directly or indirectly, in a type context).

| Kind of compound type | Example | Has these direct type components | Example |
| --- | --- | --- | --- |
| array type | `String[][]` | its **component type** | `String[]` |
| parameterized type | `Map<K, ? extends Number>` | each non-wildcard **type argument** or wildcard **bound** | `K`, `Number` |
| inner type | `Foo<Bar>.Qux` | its **outer type** | `Foo<Bar>` |

Also, every type is a type component of **itself** (so technically *every* type usages is of a type component).

A type component is always a *complete* type: the components of `String[]` are not `String` and `[]`; they are `String` and `String[]`. Likewise, the type components of the inner type `Foo<Bar>.Qux` are `Bar`, `Foo<Bar>`, and `Foo<Bar>.Qux`; `Qux` by itself is not a valid type and so is not among them.

Footnote: we're glossing over intersection types, which are complicated and non-denotable.

Footnote: The kinds of compound types listed are not disjoint: a type can have type parameters and be an inner type at the same time.

#### Type structure

Every type, thereby, has a built-in tree structure.

<a name="root-type">

We use the term **root type** to refer to the "entire" type that sits directly in a type context; that is, that is not serving as a type component of any type other than itself. For example, in `public List<String[]> foo();`, type usages of `String` and `String[]` are present, but only `List<String[]>` itself is the root type.

A type that is not compound is a **simple type**. It's represented as a single token (possibly name-qualified). But there's no meaningful difference between a simple type and a compound type; just whether its tree depth is one, or greater than one.

Footnote: Arguably, `Foo<?>` is a simple type too, though it doesn't appear as a single token.

Footnote: Because `Map.Entry` is a *static* nested class, not an "inner class", the `Map` in `Map.Entry<Foo, Bar>` is not a type component; it's covered in the next section on class usages.

## NOT type usages

### Class usages

Declaring a class automatically defines a type. That type can then have type usages of the above kinds (even if, like `System`, it would rather not!). But the class can also have **class usages**, where it is used *as just a class*. The common examples are:

* in an `import` statement
* qualifying a *static* member access
* the class name in a constructor declaration
* after the `@` sign in an annotation

These are not type usages.

#### Distinguishing type usages from class usages

Yet again, this is tough to define precisely! We have only guidelines:

| If... | it's probably... | but there are exceptions |
| --- | --- | --- |
| a compound type is allowed | a type usage | `String[].class` |
| a compound type is not allowed | a class usage | a thrown or caught exception type |
| a non-instantiable class would be unexpected | a type usage | a qualified `.this`/`.super` |
| a non-instantiable class is makes sense | a class usage | (unknown) |
| a primitive type is allowed | a type usage | `int.class` |

### Other `TYPE_USE` annotation targets

If an annotation is marked with `@Target(TYPE_USE)`, Java permits attaching it to any kind of type usage listed above.

But it also lets it be used on several other kinds of program elements that are *not* type usages:

* On a **class or type parameter** declaration. But this declaration doesn't use a type; it *defines* one. If JSpecify intends an annotation type to be usable in such locations, it will list them among its targets explicitly. (And would likely define different annotations from its type-use annotations for such locations.)
* On a **wildcard**. Not a type usage, however, the *bounds* of the wildcard (if any) are.
* On a **constructor** declaration. At least this one is a *class usage*. But a constructor doesn't have a "return type"; that type gets assembled using type arguments determined at the caller's side (which, accordingly, *does* constitute a type usage).

Footnote: [JLS](https://docs.oracle.com/javase/specs/jls/se19/html/jls-4.html#jls-4.11) describes certain constructs as "denoting the use of a type", but neither explains what the phrase means nor uses it again. These are: unbounded wildcards, constructor declarations, and the `...` in a varargs parameter declaration. The first two are excluded above, and we address the third case differently, by considering *`<type>`* `...` to be an implicit type usage of *`<type>`* `[]`.

Footnote: one more location where type-use annotations have been permitted is [considered a bug](https://bugs.openjdk.org/browse/JDK-8295807).

<a name="jspecify">

## Type usages and JSpecify nullness

Not all type usages are considered applicable to nullness annotation. The following are all excluded.

### Intrinsically non-null type contexts

* a supertype in a class declaration
* an `enum` constant declaration
* an exception type listed after `throws`
* an exception parameter type in `catch (...)` (technically not, but we treat it as such)
* after `new` or before `::new`
* in `instanceof` or a cast expression

### Intrinsically non-null type components

* any usage of a value type (today, only the 8 primitive types)
* the outer type of an inner type (e.g., the `Foo<Bar>` in `Foo<Bar>.Baz`)

Footnote: yes, a cast expression does accept and produce nullable expressions at runtime. But that's just its universal behavior; it doesn't depend on the given *type* expressing that nullability.

### Inapplicable for other reasons

* the root type (entire type) of a **local variable**
* *any* type component of a ["receiver parameter"] type (rare)

*Page content endorsed by: @kevinb9n (author),*

[receiver parameter]: https://docs.oracle.com/javase/specs/jls/se19/html/jls-8.html#jls-ReceiverParameter