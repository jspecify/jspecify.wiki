# Java version compatibility

JSpecify supports any version of Java from 8 up (when type-use annotations were added).

We don't know of any issues affecting Java 9 or higher. But...

## Issues with Java 8

If you use JSpecify annotations in code that you compile using `javac` from JDK 8, you may be affected by [this javac bug](https://bugs.openjdk.org/browse/JDK-8295314). It hasn't been fixed, and our attempts to work around it on our side haven't yielded fruit.

Workarounds:

* Avoid applying our `@NullMarked` or `@NullUnmarked` annotations to *methods*.
* Of course, if upgrading to JDK 9 is possible, that would do it. Note that you can still build with `--release 8` so that your resulting class files won't themselves require Java 9. (There are [sometimes issues](https://github.com/google/guava/issues/3990) with doing this.)
* IF the linked bug is ever fixed, upgrade to a new enough `javac` patch release. You still won't be able to use the `-Werror` option.
* Continue to build with JDK 8 but switching to use the JDK 8-compatible javac9 codebase, as explained here TODO. (and TODO: does the `-Werror problem still apply?)

## Android-specific issues

TODO
