*(Unreviewed thoughts of @kevinb9n. Work in progress.)*

This page describes type usages in the manner adopted by the JSpecify project. This information conforms to the definitions of the [Java Language Specification](https://docs.oracle.com/javase/specs/jls/se19/html/jls-4.html#jls-4.11). in spirit, but not always in detail. Discrepancies are generally intentional, as we seek a definition that has practical value for static analysis.

## Static types

Wherever a program uses a *value* in some way, there is a known *static type*, which constrains which values are acceptable. This static type might either be visible explicitly in the code, or just determined by the compiler, but either way it is fully known at compile time.

No value will "get through" that point in the code unless it conforms to that static type. Sometimes the static type performs this role directly; in other cases like a class specifying its supertype, it supports this purpose more indirectly.

Static types come in three kinds:

* The implicit type of each non-void expression (e.g., the type of `count == 0` is `boolean`)
* The implicit expected type of each expression *context* (e.g., the header of an `if` statement expects the type `boolean`)
* Type usages, *usually* explicit (e.g. the method declaration `String.isEmpty` uses `boolean` as its return type)

So, what is that last kind?

## Type usages

A *dictionary definition* of "type usage" would be more confusing than helpful. Informally, they are "places where a type is used as a variable type, return types, type arguments, supertype in a class declaration, argument to `instanceof`, *and so forth*. That might be enough to get the right idea, or you can browse the full list below.

*Roughly,* type usages are the appearances of static types that are either _explicit_ or at least _could have been_ explicit. For example, in `var s = "";` and `class Foo`, there are type usages of `String` and `Object` (respectively) there, even though `String s` and `extends Object` weren't written explicitly.

### Kinds of type usages

#### In type contexts, directly

A "type context" is simply a place where a type appears (like an "expression context" is a place where an expression appears).

Anything that sits directly in a type context is a type usage. Most type usages sit directly in a type context. The (believed complete) list of type contexts follows.

##### In signatures / APIs

The type of a:

* **Field** (for an enum constant, this is implicit)
* **Method return type** (if it's not void)
* **Parameter**, in a method or constructor (treating `...` as `[]`)
* **Record component** (which serves as all of the above at once)
* **Supertype** in a class declaration (implicitly `Object`)
* **Thrown exception** (i.e., after `throws`)
* **Upper bound** in a type parameter declaration (implicitly `Object`)
* Receiver parameter (rare)

##### In implementation code (expressions and statements)

The type...

* Of a variable
    * A **local** variable (in a statement or pattern)
    * An **exception parameter** (after `catch (`)
    * A **lambda parameter** (often implicit)
    * A **pattern variable**
* In a **cast** or **`instanceof`** expression
* After **`new`** or before `::new` (class to instantiate, supertype for an anonymous class, or array type)
* Of a **type argument** supplied to a generic method invocation or class instance creation expression (often implicit)
* In an **unbound** method reference (e.g. using `String::toUpperCase` in a context expecting `Function<String, String>`)

#### As type components

A type usage may also be a *type component* within some *compound type* (which itself sits, directly or indirectly, in a type context of one of the kinds above):

* In a parameterized type: a type argument, or a bound of a wildcard type argument
* In an array type: its component type
* In an inner type expression: its outer type; for example, `Foo<Bar>.Qux` has a type component `Foo<Bar>` (qualifying a *static* nested type, like `Map.Entry<Foo, Bar>`, is *not* an inner type expression)
* In an intersection type: its constituent types (TODO: check whether this belongs here)

Types therefore have a tree structure. We also consider any type to be a type component of itself. Types that are not compound types are called *simple types*, represented either as a single token or a *qualified* single token. They are, however, not that different from a compound type whose tree depth happens to be 1.

Note that a type component is always a *complete* type unto itself: the components of `String[]` are not `String` and `[]`; they are `String` and `String[]`. Likewise the components of `Foo<Bar>.Qux` are `Bar`, `Foo<Bar>`, and `Foo<Bar>.Qux`; just `Qux` is not among them.

## NOT type usages

### Class usages

Declaring a class automatically defines a type. That type can then have type usages of the above kinds (even if, like `System`, it doesn't want to!). But the class can also be used *as just a class*. The common examples are:

* in an `import` statement
* qualifying a *static* member access
* the class name in a constructor declaration
* after the `@` sign in an annotation

#### Distinguishing type usages from class usages

Yet another thing that is difficult to define precisely.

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

The JLS describes certain situations as "denoting the use of a type", but doesn't explain what that means or use the phrase again. These are: unbounded wildcards, constructor declarations, and the `...` in a varargs parameter declaration. The first two are excluded above, and we address the third case differently, by saying above that *`<type>`* `...` constitutes an implicit type usage of *`<type>`* `[]`.

---

## Appendix: categorically non-null type usages

*(TODO: this belongs elsewhere)*

These kinds of type usages *naturally* exclude `null`, so nullness annotations are not relevant there:

* Any usage of a value type (today, only the 8 primitive types)
* The type after `new` or before `::new`
* A thrown or caught exception type
* A supertype in a class declaration
* The type in `instanceof` (will never match `null`)
* The type in a cast expression (yes, it casts null-to-null, but that's just standard behavior, not dependent on the type's nullness)
* A receiver parameter type (rare)
* The outer type of an inner type expression in any context
