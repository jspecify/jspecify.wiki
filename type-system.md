## The type system model

*(Unreviewed thoughts of @kevinb9n. Work in progress.)*

Understanding the [basic model](basic-model) should be enough to handle most situations. But at some point it might fall short, or you might crave a deeper understanding of "how to think like an analyzer".

It's now time to understand the Jspecify **type system**!

### What's a type system?

To really understand a type system probably requires passing at least one full graduate-level course in type theory. Our goal isn't to jump five levels deeper than the basic model, just one.

Fortunately, there's a simplified understanding that should serve us just fine here. A type system specifies:

* How to produce a set of types for a program context (based on user code).
* A set of calculations over those types. Most importantly, a *type conversion* is a rule that permits type A to be supplied somewhere type B was expected.

Of course, Java itself defines a type system, spelled out in detail in [the Java Language Specification (JLS)](https://docs.oracle.com/javase/specs/jls/se19/html/jls-4.html).

TODO
