## The type system model

The [basic model](basic-model) should be enough for most users to handle most situations (we think). But at some point it might fall short, or you might crave a deeper understanding of "how to think like an analyzer".

It's now time to understand the Jspecify **type system**!

### What's a type system?

A type system defines:

* How to produce a set of types (based on user code).
* A set of calculations over those types. Most importantly, *type conversions* answer the question "can type A be supplied where type B is expected?"

Of course, Java itself defines a type system, spelled out in detail in the JLS.

TODO