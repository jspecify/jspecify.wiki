## The type system model

The [basic model](basic-model) should be enough for most users to handle most situations (we think). But at some point it might fall short, or you might crave a deeper understanding of "how to think like an analyzer".

It's now time to understand the Jspecify **type system**!

### What's a type system?

A type system defines:

* Types, which can be thought of as uniquely named sets of values. For example, `real` may denote the type that has as its value set all real numbers.
* How to produce a set of types for a program context (based on user code). When this can be done without requiring the user to specify a type lexically (in program source) it's called *inference*.
* A set of calculations over those types. Most importantly, *unification* determines when one type can be substituted for another to make two types equal; in other words, unification can answer the question "can type A be supplied where type B is expected?". 

Of course, Java itself defines a type system, spelled out in detail in [the Java Language Specification (JLS)](https://docs.oracle.com/javase/specs/jls/se19/html/jls-4.html).

#### Subtyping

TODO

TODO