From the length of this page, type usages will seem very complicated! And there are a lot of *kinds* of them to discuss, and many things that *seem* like type usages which we need to disclaim. But it's a simple concept at heart!

## Static types

Wherever a program uses a *value* in some way, there is a "static type", known to the compiler, that controls which values are acceptable. No value that doesn't fit that static type will get through. Static types also crop up in a few other places, like a class's supertype, where they'll serve that same purpose but indirectly.

This static type may be explicit in the source code, or it may be implicit (for example, wherever `var` is used), but it is always deterministic at compile-time.

Static types include:

* A type for every non-void expression, which is *calculated* by the type system rather than explicit in the code
* An *expected* type for every expression context (such as an argument to a method invocation expression), also calculated
* Proper **type usages**, usually (but not always) explicit; *these* are what this page is about!

## Kinds of type usages

A type usage appears either:

* directly in a *type context* (next), or
* as a *type component* within some other type (which itself sits, at some depth, in a type context)

### Type contexts

A type context has one of the following kinds.

#### In signatures / APIs

* A field type (for an enum constant, this is implicit)
* A parameter type in a method or constructor, treating `...` as `[]`
* A method return type
* A record component type (serving as all of the above at once)
* A thrown exception type
* A receiver-parameter type (obscure)
* A supertype in a class declaration (implicitly `Object`)
* An upper bound type in a type parameter declaration (implicitly `Object`)

#### In implementation code (expressions and statements)

* Variables
    * A local variable type (in a statement or pattern)
    * A caught exception type (exception parameter)
    * A parameter type in a lambda expression (often implicit)
* The type in a cast or `instanceof` expression
* The type after `new` (class to be instantiated, supertype for an anonymous class, or array type; for an enum constant initializer, implicit) or before `::new`
* A type argument supplied to a generic method or constructor (often implicit)
* A type used in an *unbound* method reference (a reference to a static method has only a *class usage*)

### Type components

* In a parameterized type: a type argument, or a bound of a wildcard type argument
* In an array type: its component type
* In an inner type expression: its outer type; for example, `Foo<Bar>.Qux` has a type component `Foo<Bar>` (name-qualifying a *static* nested type, like `Map.Entry<Foo, Bar>`, is not an inner type expression)
* In an intersection type: its constituent types (TODO: does this make sense?)

## What can these types be?

The types that can serve as these static types include:

* Predefined types, like `int` or the null type
* Types defined by class declarations, like `String` or an anonymous class type
* Type variables, defined by type parameter declarations, `java.util.List#E`
* Composed types, assembled ad-hoc from other types, like `List<String[]>`

Notice that even non-denotable types can have type usages, if they're implicit ones.

## Not type usages

### Class usages

Class usages, such as import statements, resemble type usages but are distinct. An easy way to tell the difference is if the usage would still make logical sense even with a non-instantiable class like `java.lang.System`; class usages do, but type usages don't (as the list above should make clear). Kinds of class usages are [listed here](https://docs.oracle.com/javase/specs/jls/se19/html/jls-6.html#jls-6.5.1).

### Allowed `TYPE_USE` targets

To let an annotation type apply to type usages we use the target type `ElementType.TYPE_USE`. Unfortunately, it automatically implies `ElementType.TYPE` (which means "class") and `ElementType.TYPE_PARAMETER`, and there's no way to tell it not to. These are not type usages.

Type-use annotations are also allowed on wildcards. A wildcard is also not a type usage (its *bounds*, if it has any, are).

### "Denote the use of a type"?

The following three cases are also not type usages. JLS claims they "denote the use of a type", but never uses that phrase again, even to explain what it means. We've uncovered no purpose for this statement so far.

* An unbounded wildcard (covered above, along with other wildcards).
* A constructor declaration. There is a *class usage* here. But a constructor doesn't have a "return type" or its equivalent; that type is assembled using type arguments determined at the caller's side.
* The `...` in a varargs parameter declaration. Instead, we say above that *`<type>`* `...` constitutes a type usage of *`<type>`* `[]`; *`<type>`* itself is then a type component of that type.

## Categorically non-null type usages

Some type usages naturally exclude null:

* Any usage of a value type (primitive type)
* Type after `new` or in similar member reference
* Thrown or caught exception type
* Outer type of an inner type expression in any context
* Receiver parameter type
* Supertype in a class declaration
* The type in `instanceof` (will never match `null`)
* The type in a cast expression (yes, it casts null-to-null, but that's just standard behavior regardless of what type is given)

## Links

[JLS 4.11](https://docs.oracle.com/javase/specs/jls/se19/html/jls-4.html#jls-4.11).
