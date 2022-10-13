*(Unreviewed thoughts of @kevinb9n. Work in progress)*

JSpecify-based findings come in two distinct forms:

1. **Annotation validation:** here's where JSpecify annotations are being used wrong.
2. **Primary analysis** (e.g., "nullness analysis"): given information gained from JSpecify annotations, here is a potential problem in the actual code.

This is a bit analogous to the difference between [`EqualsTester`](https://www.javadoc.io/doc/com.google.guava/guava-testlib/latest/com/google/common/testing/EqualsTester.html), which checks whether an `equals` method is broken, and a plain assertion like `assertEquals(e, a)` (or [`assertThat(a).isEqualTo(e)`](https://truth.dev/api/latest/com/google/common/truth/Subject.html#isEqualTo%28java.lang.Object%29)), which finds *other* problems while *assuming* `equals` is correct.

A Java compiler does catch *some* issues of Kind 1 already. But in a brand new language, we could make it responsible for finding *all* of them. Especially if all were reported as errors (not warnings), we would never have to worry about them again.

But in this reality, during an analysis of Kind 2 we might encounter code that would have failed Kind 1. The reason might be

* It's a dependency of the code under analysis, and was never analyzed by a correct and compliant analyzer itself.
* The analyzer is/was missing information (for example, encountering an annotation whose class is not found).
* Findings have been ignored or suppressed.
* Or even because this analyzer is reporting findings of both kinds in the same pass.

Code that is performing primary analysis (Kind 2) of source code *ought* to perform best-effort annotation validation (Kind 1) of this code as well (because if it doesn't, who will?) But there will always be situations where it needs to draw information from a malformed usage.

For example, suppose you are null-analyzing (Kind 2) this method signature:

```java
void bar(@Nullable @NonNull foo);
```

The annotations on the `bar()` parameter are, of course, a logical contradiction, and JSpecify does not define a precedence rule to settle the issue either. So, being a primary analysis tool for this code, we *should* report this problem.

But next suppose we're analyzing the client code `bar(null)` -- or perhaps we are a library that uses nullness information in some other manner besides primary nullness analysis.

The official answer is: the annotations are both unrecognized, and the meaning is just as if neither was present. But in this case we're not obligated to discover and report the error at all. We are entitled to *trust* whatever annotations we see. For example, suppose we're iterating through a list of all methods in a class that have `@Nullable` return types. We can behave as if those return types are nullable; we don't have to also check whether `@NonNull` is present.
