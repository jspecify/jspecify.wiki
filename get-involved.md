If you're good at collaborating, and interested in the future of static analysis for Java and related languages, we'd love to have you get involved in our project!

## Too late?

Okay, we've been working on this a *long* time, it's true. But it's all been groundwork. Almost everything about the project is still subject to change. Your feedback will absolutely matter.

## Some things to do

* Join our new [Google Group](https://groups.google.com/g/jspecify-discuss), ask questions or just introduce yourself
* [Review our documents](../wiki) and send us feedback
* If you are brave, you can peruse [open issues](../issues), and comment or emojify, or file new ones
* Think about your criteria for adopting JSpecify annotations in your code/tool/etc., and let us know what you need
* Are there any tools and libraries you use that you'd like to support JSpecify? Please tell them about us!

## Kicking the tires?

Of course, a key thing you might want to do is analyze your codebase using the finely-specified JSpecify semantics to see what blows up or what becomes annoying. Unfortunately, it's still a bit early for that: no tool fully supports our specification just yet. The first to do so should be our Reference Checker, but it's not ready for prime time quite yet. (You can find it if you're crafty, but we warned you!)

## If editing code/javadoc...

Run `./gradlew` to build artifacts, or `./gradlew publishToMavenLocal` to install artifacts to your Local Maven Repository.

As you edit, run `./gradlew :spotlessApply` to reformat the code.

After updating .java files, one way to update the static hosted generated files:

```
./gradlew javadoc && rsync -a --delete build/docs/javadoc/ docs/static/docs/api
```

Of course, watch for warnings from the javadoc build.

## Editing docs / web site content

See [docs/README](../blob/main/docs/README.md).