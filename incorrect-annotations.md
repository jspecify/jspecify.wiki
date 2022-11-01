*(Unreviewed thoughts of @kevinb9n. Work in progress)*

## Background terminology

The code that an analyzer or compiler is looking for findings *in* is called the "code under analysis" ("CUA"). Any other code that is not being analyzed itself, but from which information might be drawn to *aid* in processing the CUA, is called "dependency code".

## Primary analysis vs. annotation validation

JSpecify exists to support "primary analysis", with the first example being "nullness analysis". Primary analysis looks for actual bugs that may have already existed in your code.

In order to do that, we define a set of annotations to be added to your code. Since those annotations could themselves be misused, we now have a few more bugs to look for: misuses of the annotations themselves! We might perhaps call this "secondary analysis", but we'll more plainly call it "annotation validation". This analysis finds problems that didn't even exist before you adopting JSpecify; its purpose is to help you to provide information correctly to the primary analysis.

It's often useful to differentiate these two kinds of behavior, even if in practice a single tool might perform both.

* **KIND 1: Primary analysis:** given information gained from JSpecify annotations, look for real potential problems in the code.
* **KIND 2: Annotation validation:** look for where JSpecify annotations are used wrong.

(It's a bit confusing that Kind 1 and Kind 2 are out of "chronological order" (more or less). But it would be at least as confusing if something called "primary" were not Kind 1.)

Outside the realm of static analysis, there's an analogous distinction between the Kind 2 [`EqualsTester`](https://www.javadoc.io/doc/com.google.guava/guava-testlib/latest/com/google/common/testing/EqualsTester.html), which checks whether an `equals` method itself is broken, and a Kind 1 assertion, like `assertEquals(e, a)` (or [`assertThat(a).isEqualTo(e)`](https://truth.dev/api/latest/com/google/common/truth/Subject.html#isEqualTo%28java.lang.Object%29)), which merely *assumes* `equals` is correct in order to find other more interesting problems.

If we were defining a brand new programming language, we could make the compiler itself find all Kind 2 issues and report them as errors. This is brilliant because you then never have to worry about them again! And indeed, a Java compiler does catch *some* issues of Kind 2 already, but there are quite a few more that it cannot.

JSpecify strives to give precise definitions for how its annotations are to be used and what they *mean* in each circumstance. But nonetheless, due to the above, a tool must always be prepared to encounter *dependency* code that would not have passed Kind 2 analysis. Perhaps it was never analyzed, or was analyzed by a buggy or non-compliant analyzer, or its findings were simply ignored.

In theory it might use similar handling even for the CUA -- if it wishes to highlight findings of both kinds in a single pass.

An analyzer performing primary analysis (Kind 1) of the CUA is strongly expected to perform best-effort annotation validation (Kind 2) for the same code at the same time. After all, if it doesn't, who will? But there might always be situations where it needs to draw information 

For example, suppose you are null-analyzing (Kind 1) this method signature:

```java
void bar(@Nullable @NonNull foo);
```

The annotations on the `bar()` parameter are, of course, a logical contradiction, and JSpecify does not define a precedence rule to settle the issue either. So, being a primary analysis tool for this code, we *should* report this problem.

But next suppose we're analyzing the client code `bar(null)` (or perhaps a library that similarly makes use of nullness information). Here the `bar()` method is not part of the CUA, only a dependency.

Officially, these annotations are both unrecognized, and the meaning is as if neither was present. But it's presently unclear to what degree this Kind 1 analyzer or library is *responsible* for recognizing this fact and modifying its behavior accordingly (*potentially* even reporting the original problem itself, though it is outside the CUA). The alternative is to agree that this Kind 1 analyzer is entitled to *trust* whatever annotations it sees first in the dependency.

One way to resolve this would be to say: officially, this Kind 1 analyzer or library should take all available information into account, thereby recognize the flaw in `bar`'s specification, and behave as though neither annotation were present. (It could *perhaps* also optionally issue a finding to the effect of "you are depending on a malformed API", but we would not require this.) So, if the analyzer doesn't do that, it would be out of compliance with JSpecify (it might choose that anyway for reasons like performance).

Another option would be to say that the Kind 1 analyzer or library is entitled to assume that annotations were used correctly, and have basically "garbage in, garbage out" behavior if they were not.

Note that in either case, there is a well-defined answer for what the actual *meaning* of the annotations is. It is only that in the second option, failing to validate one's own annotations could result in analyzers of your _dependents_ making erroneous conclusions.