*(Unreviewed thoughts of @kevinb9n. Work in progress.)*

## Static types

Wherever a program uses a *value* in some way, there is a known *static type*, which constrains which values are acceptable. No value will "get through" that point unless it conforms to that static type. Sometimes the static type performs this role directly; in other cases like a class specifying its supertype, it supports this purpose more indirectly.

This static type might be explicit in the source code, or it might be implicit (for example, wherever `var` is used, or the implicit `extends Object` of a class declaration). Most (but not all) implicit static types are the types of non-void expressions, and the expected types of expression contexts; these are always calculated by the compiler, but are bona fide static types because they are deterministic at compile time.

"Type usages" are... all the other occurrences of static types *besides* those computed expression and expression context types. That's an awkward definition, but it really is easier to understand what a type usage is by browsing the list of all the kinds!

## Kinds of type usages

### In type contexts (directly)

Most type usages sit directly in a type context. A type context has one of the following kinds.

#### In signatures / APIs

The type of a:

* **Field** (for an enum constant, this is implicit)
* **Method return type** (if it has one)
* **Parameter**, in a method or constructor, treating `...` as `[]`
* **Record component** (serving as all of the above at once)
* **Supertype** in a class declaration (implicitly `Object`)
* **Thrown exception** (i.e., after `throws`)
* **Upper bound** in a type parameter declaration (implicitly `Object`)
* Receiver parameter (rare)

#### In implementation code (expressions and statements)

The type...

* Of a variable
    * A **local** variable (in a statement or pattern)
    * A **caught exception** (exception parameter)
    * A **lambda parameter** (often but not always implicit)
* In a **cast** or **`instanceof`** expression
* After **`new`** or before `::new` (class to instantiate, supertype for an anonymous class, or array type)
* Of a **type argument** supplied to a generic method or constructor (often implicit)
* In an **unbound** method reference (e.g. using `String::toUpperCase` as a `Function<String, String>`)

### As type components

A type usage may also be a *type component* within some *compound type* (which itself sits, directly or indirectly, in a type context of one of the kinds above):

* In a parameterized type: a type argument, or a bound of a wildcard type argument
* In an array type: its component type
* In an inner type expression: its outer type; for example, `Foo<Bar>.Qux` has a type component `Foo<Bar>` (qualifying a *static* nested type, like `Map.Entry<Foo, Bar>`, is *not* an inner type expression)
* In an intersection type: its constituent types (TODO: check whether this belongs here)

Types therefore have a tree structure. We also consider any type to be a type component of itself. Types that are not compound types are called *simple types*, represented either as a single token or a *qualified* single token. They are, however, not that different from a compound type whose tree depth happens to be 1.

Note that a type component is always a complete type unto itself: the components of `String[]` are not `String` and `[]`; they are `String` and `String[]`. Likewise the components of `Foo<Bar>.Qux` are `Bar`, `Foo<Bar>`, and `Foo<Bar>.Qux`; just `Qux` is not among them.

## NOT type usages

### Class usages

Declaring a class automatically defines a type, which can have type usages of the above kinds. But the class can also be used *as just a class*. The common examples are:

* in an `import` statement
* qualifying a *static* member access
* the class name in a constructor declaration
* after the `@` sign in an annotation

Guidelines for distinguishing type usages from class usages:

* If a compound type can be used, it's probably a type usage
   * (`String[].class` is a weird case)
* If a compound type can't be used, it's probably a class usage
   * (a thrown or caught exception is a weird case)
* If the usage makes no sense for a non-instantiable class like `System`, it's probably a type usage
   * (a qualified `.this`/`.super` expression is a weird case)
* If it still makes sense, it's probably a class usage
   * (there must be a weird case)
* If a primitive type could be used, it's probably a type usage
   * (`int.class` is a weird case)

### Other allowed `TYPE_USE` targets

To let an annotation type apply to type usages, we use the target type `ElementType.TYPE_USE`. Unfortunately, doing so automatically implies `ElementType.TYPE` (which means "class") and `ElementType.TYPE_PARAMETER` as well, and there's no way to tell it not to. But class declarations and type parameter declarations are not type usages.

#### "Denote the use of a type"?

JLS claims these cases "denote the use of a type", and allows type-use annotations to be used on them. But they are not type usages, and it is nonobvious what type-use annotations in these positions should mean.

* An "unbounded wildcard". Actually, type-use annotations ended up being allowed on *any* wildcard. But a wildcard is not a type usage (its *bounds*, if any, are).
* A constructor declaration. There is a *class usage* here. But a constructor doesn't have a "return type" or its equivalent; that type is assembled using type arguments determined at the caller's side.
* The `...` in a varargs parameter declaration. In this case, it *does* make sense for this to be annotatable, but we address it differently above, by saying above that *`<type>`* `...` constitutes a type usage of *`<type>`* `[]`.

## Categorically non-null type usages

These kinds of type usages naturally exclude `null`, so nullness annotations are not relevant there:

* Any usage of a value type (today, only the 8 primitive types)
* The type after `new` or before `::new`
* A thrown or caught exception type
* A supertype in a class declaration
* The type in `instanceof` (will never match `null`)
* The type in a cast expression (yes, it casts null-to-null, but that's just standard behavior independent of the type)
* A receiver parameter type (rare)
* The outer type of an inner type expression in any context

## Links

[JLS 4.11](https://docs.oracle.com/javase/specs/jls/se19/html/jls-4.html#jls-4.11).
