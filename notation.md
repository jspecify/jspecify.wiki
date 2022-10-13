# Notation for null-augmented types

(Unreviewed thoughts of @kevinb9n. Work in progress.)

## The problem

In prose and in other non-code contexts, how can we **identify a specific [augmented type](glossary)**? We wish this scheme to be:

* Unambiguous: it is always known precisely which augmented type is meant.
* Unique: we'd rather there weren't two valid ways to refer to the same type.
* Informative: we'd like the nullness each type [component](glossary) to be readily apparent from looking at it.

## Non-goals

* We'll assume that names are fully-qualified whenever necessary; that takes care of name ambiguity.
* We'll assume that unqualified type variable names like `T` are used only when the intended type parameter declaration is clear from context.
* We'll set aside questions of how to identify [non-denotable](glossary) types.

## The simple approach

With Java [base types](glossary), accomplishing this is trivial: we just write the same string of characters we would write in Java code: `Map<? extends Number, mypkg.List<T>>`. What could be easier?

But trying to do the same for augmented types hits a few problems:

* Which augmented type we mean might depend on whether we are in null-marked code.
* In null-marked context, or for a "categorically non-null type usage", `Foo` and `@NonNull Foo` appear to be distinct types, but are not.
* The nullness of an unprojected type variable is not depicted (its bound must be consulted to see whether it is non-null or [parametric](glossary)).

(Each fails one of our three goals, respectively.)

## Notation 1: longhand

A simple fix to continue using literal Java code is to follow two rules:

* Assume null-UNmarked context.
* Always include a literal `@NonNull` on every non-null type usage, even when redundant.

This will serve. But, given that non-null types are extremely common, it can be highly unpleasant: `@NonNull Map<@NonNull Key, @NonNull int @NonNull []>`. Yuck!

## Notation 2: shorthand

TODO 
