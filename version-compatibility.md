JSpecify supports any version of Java from 8 up (which is when type-use annotations made their debut).

However, we recommend _building_ with as new a version of javac as you can. You can still ensure compatibility with versions as old as Java 8 by setting `--release`. (Setting `-target`/`targetCompatibility`, by contrast, does _not_ ensure compatibility.)

We also recommend updating your runtime past Java 8 (not just for better JSpecify support but for performance improvements (e.g., compact strings) and more).

## Issues with Java 8

### Compile time

If you compile with `javac` from JDK 8, and use `@NullMarked` on any methods or constructors, you may be affected by [this javac bug](https://bugs.openjdk.org/browse/JDK-8295314). It hasn't been fixed, and our attempts to work around it on our side haven't been fruitful.

Your workarounds:

* "Don't do that" (don't apply `@NullMarked` to methods or constructors; on the other hand, we think `@NullUnmarked` should be fine)
* Of course, if upgrading to a newer JDK is possible, that would fix it. You can still build with `--release 8` so that you can still *run* on Java 8. (There are sometimes reasons that getting a build to work with `--release` can be challenging ([example](https://github.com/google/guava/issues/3990)), but it's usually trivial, and [if it doesn't immediately work, you can try `--system` instead](#very-rough-notes-on-selecting-a-jdk-to-build-with). If the code then builds without error, you're safe.) TODO: This may still produce _warnings_.
* IF the linked bug is ever fixed, upgrade to a new enough `javac` patch release. You still won't be able to use the `-Werror` option.
* Continue to build with JDK 8 but switching to use the JDK 8-compatible javac9 codebase, as explained [here](https://github.com/jspecify/jspecify/issues/302#issuecomment-1309670021) TODO: say more. (and TODO: does the `-Werror` problem still apply? Probably?)

TODO: Note that JDK 8 is more likely to have problems with type-use annotations in general ([example](https://github.com/google/auto/blob/91d5f32c6a749fde31085b99387028726321c2ee/value/src/test/java/com/google/auto/value/processor/AutoValueCompilationTest.java#L1458))

TODO: And write about [upgrading Error Prone](https://github.com/jspecify/jspecify/issues/302#issuecomment-2225976703) if necessary.

### Runtime

There are two kinds of problems, one that can arise if you do _not_ put the JSpecify annotations on your classpath and one that can arise if you do:

If you run with JDK 8, do _not_ put the JSpecify annotations on your classpath, and use reflection on types that use type-use annotations like `@Nullable` and `@NonNull`, Java may throw exceptions. This is caused by [JDK-8152174](https://bugs.openjdk.org/browse/JDK-8152174), which is fixed under newer JDKs. (This problem exists with any type-use annotations; it's not specific to JSpecify annotations.)

If you run with JDK 8, _do_ put the JSpecify annotations on your classpath, and use reflection on _`NullMarked` itself_ (not merely on an API that _uses_ `NullMarked`, Java may throw exceptions. This is caused by our support for putting `@NullMarked` on a module, since modules aren't supported under Java 8. (One possible way to end up performing reflection on `NullMarked` itself is to ask Mockito to mock a class that is annotated with `@NullMarked`. If you want to mock such a class under Java 8, you can try opting out of copying annotations by calling [`MockSettings.withoutAnnotations`](https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/MockSettings.html#withoutAnnotations()).)

## Issues with newer versions of javac and `--release 8`

You may see "warning: unknown enum constant ElementType.MODULE." This can happen...

- if you use `@NullMarked` in your own code or...
- if you use some Error Prone releases prior to 2.29.0 and even one of your _dependencies_ uses `@NullMarked`.

If you're using Error Prone, you'll probably want to upgrade.

If you use `@NullMarked` in your own code, we don't know of ways to eliminate the warning until you can upgrade your runtime past Java 8 and thus remove `--release 8`. You can at least avoid setting `-Werror`, which promotes that warning to a build error. (Some people may be interested in [some more complex ideas that we've floated](https://github.com/jspecify/jspecify/issues/302#issuecomment-2310546890).)

## Issues with javac before version 22

The JSpecify annotations, like some other artifacts of nullness annotations (e.g., the Checker Framework, Eclipse), are _type-use_ annotations. This enables them to be used in more locations, such as on the type argument in `Future<@Nullable String>`. Unfortunately, javac had a bug that prevented type-use annotations from being seen by whole-program annotation processors, such as Dagger. If you use one of these, you'll need to upgrade to JDK 22 in order to use any type-use annotations with it.

For more information, see https://jspecify.dev/docs/whether#annotation-processors.

## Very rough notes on selecting a JDK to build with

In general, prefer to build with the newest version that you can, setting flags to tell it to maintain compatibility with the version you're actually targeting. One approach might be:

- Build with the newest JDK, setting `--release` to the version you're targeting. If this works, you're done.
- If that doesn't work, it might be because you're using internal JDK APIs from your target JDK version. (`--release` is incompatible with `--add-exports`.) To make your build support them, set `--system` to point to the _target_ JDK, and set `-source` and `-target` to the version of that target JDK.
- If that doesn't work, it might be because you're using preview features. In that case, you'll probably need to build with the same version of the JDK that you're targeting. If it's possible to restrict your use of preview features to a small number of subprojects, then perhaps you can at least use that version only to build those subprojects.
- Someday, the JDK will finally drop support for targeting Java 8. If that happens, and if you're still targeting Java 8, then you'll have to stick with whatever the newest version that supports targeting Java 8 is. (As of this writing, a recent preview version of JDK 24 still supports Java 8.)

(With these approaches, you will not normally need [Animal Sniffer](https://www.mojohaus.org/animal-sniffer/), though it can remain useful on occasion, such as when targeting the same library at both JRE and Android users.)