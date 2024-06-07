This page describes type usages in the manner adopted by the JSpecify project. It's largely based on [Java Language Specification 4.11](https://docs.oracle.com/javase/specs/jls/se22/html/jls-4.html#jls-4.11), but there are a few intentional discrepancies.

## The short answer

In Java code, a **type usage** happens wherever some type is being indicated. Common examples: in a variable declaration, return type, supertype listed in a class signature, cast expression, etc. (A complete list is below.)

In `var s = "";` and in `class Foo {}` we have *implicit* type usages of `String` and `Object`. Whether we care about including implicit type usages as "real" type usages depends on the context.

Each expression has a static type, computed by the compiler; as does each expression context. In some useful senses these are also "usages" of the type, but they are *not* considered "type usages".

## Kinds of type usages

A type usage always appears in a *type context*, either directly or as a *type component* of some other type expression.

<a name="type-context">

### In a type context

Just as an "expression context" is a "slot" that an expression fills in, a **type context** is a place where a type usage can appear. Anything that sits in a type context is a type usage. We'll now list all the kinds of type contexts (as of Java 19).

#### In signatures / APIs

The type of a...

* **field** declaration (for an enum constant, this is implicit)
* **method return type** (if it has one)
* **parameter** of a method or constructor (treating `...` as `[]`; including a "receiver parameter" (rare))
* **supertype** in a class declaration (by default, `Object`)
* **upper bound** in a type parameter declaration (by default, `Object`)
* **thrown exception** (i.e., after `throws` in a signature)
* **record component** (since it serves as all of the above at once)

#### In implementation code (statements and expressions)

**Implementation code** is the contents of a method body, constructor body, or initializer, excluding local classes *within* them (except the parts that themselves meet this definition!).

The type...

* of a **variable** declaration (local variable, exception parameter, or lambda expression parameter)
* in a **cast** or **`instanceof`** expression
* after **`new`** or before `::new` (class or array type to instantiate, or supertype for an anonymous class)
* of a **type argument** supplied to a generic method invocation or class instance creation expression (e.g., in `Lists.<String>of()`), including via member reference
* in an **unbound method reference** to an instance method (e.g. the `String` in `String::toUpperCase`)

Footnote: Resource variables and pattern variables are considered local variables, here.

<a name="type-component">

### As type components

The other kind of type usage is as a **type component** within some broader **compound type** (which in turn sits, directly or indirectly, in a type context).

| Kind of compound type | Example | Has these direct type components | Example |
| --- | --- | --- | --- |
| array type | `String[][]` | its **component type** | `String[]` |
| parameterized type | `Map<K, ? extends Number>` | each non-wildcard **type argument** or wildcard **bound** | `K`, `Number` |
| inner type | `Foo<Bar>.Qux` | its **outer type** | `Foo<Bar>` |

Every type is also a type component of **itself**. So, technically *every* type usage is of a type component.

A type component is always a *complete* type: the components of `String[]` are not `String` and `[]`; they are `String` and `String[]`. Likewise, the type components of the inner type `Foo<Bar>.Qux` are `Bar`, `Foo<Bar>`, and `Foo<Bar>.Qux`; `Qux` by itself is not a valid type and so is not among them.

Footnote: The kinds of compound types listed are not disjoint: a type can have type arguments and be an inner type at the same time.

Footnote: we're glossing over intersection types, which are complicated, and non-denotable anyway.

#### Type structure

Every type, thereby, has a built-in tree structure.

<a name="root-type"></a>

We use the term **root type** to refer to the "entire" type that sits directly in a type context, not serving as a type component of any type other than itself. For example, in `public List<String[]> foo();`, type usages of `String` and `String[]` are present, but only `List<String[]>` itself is the root type.

A type that is not compound is a **simple type**. It's usually represented as a single token (though possibly name-qualified, and `Foo<?>` is an apparent exception). But there's no meaningful difference between a simple type and a compound type; just whether its tree depth is one, or greater than one.

Footnote: Because `Map.Entry` is a *static* nested class, not an "inner class", the `Map` in `Map.Entry<Foo, Bar>` is not a type component; it's covered in the next section on class usages.

## NOT type usages

### Class usages

Declaring a class automatically defines a type. That type can then have type usages of the above kinds (even if, like `System`, it would rather not!). But the class can also have **class usages**, where it is used *as just a class*. The common examples are:

* in an `import` statement
* qualifying a *static* member access
* the class name in a constructor declaration
* after the `@` sign in an annotation

These are not type usages, and can't bear type-use annotations. (Just imagine if the last case could!)

#### Distinguishing type usages from class usages

Guidelines:

* If a compound or primitive type might make sense here, it's probably a type usage.
* If a non-instantiable class might make sense here, it's probably a class usage.
* If what you're saying implicitly applies to subclasses/subtypes too, it's probably a type usage.

### Note on grammar

Grammatically speaking, we use a "type expression" to indicate a type; the JLS calls this an `UnannType`. When talking about a type usage, we also take into account any type-use annotations which may have preceded that, as well as C-style array syntax which might appear later.

### Other `TYPE_USE` annotation targets

An annotation marked with `@Target(TYPE_USE)` can be attached to any kind of explicit type usage listed above. But, confusingly, it *also* automatically lets it be used in a few other places:

* On a **class or type parameter** declaration. But this declaration doesn't use a type; it *defines* one.
* On a **wildcard**. Not a type usage, however, the *bounds* of the wildcard (if any) are.
* On a **constructor** declaration. This one is, at least, a *class usage*. But a constructor doesn't have a "return type"; that type gets assembled using type arguments determined at the caller's side (which, accordingly, *does* constitute a type usage).

While JSpecify type-use annotations *can* be placed in these locations, they are defined to have no meaning in that case. If an annotation is intended to go on a type parameter, for example, we would list `@Target(TYPE_PARAMETER)` explicitly, even though it is technically redundant.

Footnote: [JLS](https://docs.oracle.com/javase/specs/jls/se19/html/jls-4.html#jls-4.11) describes certain constructs as "denoting the use of a type", but neither explains what the phrase means nor ever uses it again. These are: unbounded wildcards, constructor declarations, and the `...` in a varargs parameter declaration. This is irrelevant for our purposes: the first two are already excluded above, and we address the third case differently, by considering *`<type>`* `...` to be an implicit type usage of *`<type>`* `[]`.

Footnote: one more location where type-use annotations have been permitted is [considered a bug](https://bugs.openjdk.org/browse/JDK-8295807).

---

TODO re "three main kinds" near the top: _type members_ are post-substitution, and the types in their signatures seem like static types too. In `class StringList implements List<String> { @Override public NotAString get(int i) { ... } }`, the `NotAString` is checked against such a computed type (and fails). Does it constitute a type usage?? Other cases too?
