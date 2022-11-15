This page describes various future projects we might take on. It's too soon to know which of them we will tackle.

### Nullness support

Most of our attention is going toward trying to help our new nullness annotations succeed. It will also need ongoing improvements for a while.

### Other annotation domains

Candidates, only approximately ordered:

1. Must-use-result / May-ignore-result [#200](../issues/200)
1. Must-close-returned-resource
1. Method can be inlined
1. Declaration-site variance (approximately) [#72](../issues/72)
1. Parameter must be compile-time constant

### Other aspects of static analysis

Our goal is to take the brakes off of static analysis technology. We believe we can do this, and provide much better experiences for users, if we build common solutions for much more than just annotations.

1. Standardized format for external annotation overlay files ("stub files")
1. A shared single-source-of-truth repository for JDK overlay files
1. Standardized suppression strings [#55](../issues/55)
1. Libraries to interpret JSpecify information for popular code-inspection APIs [#220](../issues/220)
1. Plugin API for deriving normally-annotation-based information about code

### Upstream

In some cases our work might serve to "incubate" features that eventually end up part of the Java platform.

1. Add use-site nullable types to the Java language.
2. Null-annotate the JDK class libraries.
3. Promote our overlay file mechanism to somewhere.
