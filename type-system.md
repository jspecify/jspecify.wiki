## The basic model

We hope that most users will need only a basic understanding of what JSpecify nullness annotations. That basic model goes something like this:

* In Java, wherever references can flow through a program (for example being stored in a variable), a "static type" is always specified in the code. This type restricts which references can go through. Unfortunately, it always allows `null`!
* Wherever one of these types appears, JSpecify lets us add a simple extra bit of related information: "and is `null` okay here?"
* A nullness analyzer uses that information in various smart ways to discover potential bugs: somewhere `null` could flow to unallowed, or somewhere that could try to dereference `null` and trigger a `NullPointerException`. Most likely, either that code is wrong, or else we need to adjust the annotations wherever the value came from (or wherever it's going).

In this model, we don't go into detail about exactly *how* a nullness analyzer decides what's okay and what isn't. It's usually enough to simply think through "how would it stop `null` from getting where it's not allowed?"

## The type system model

At some point you might find yourself wanting a deeper understanding of "how to think like an analyzer" than this. It's now time to understand the Jspecify **type system**.

### What's a type system?

A type system defines:

* How to produce a set of types (based on user code)
* A set of calculations over those types; most importantly, *type conversions*.

Of course, Java itself defines a type system, spelled out in detail in the JLS.

TODO
