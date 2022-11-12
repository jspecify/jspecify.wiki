## Building

Run `./gradlew` to build artifacts, or `./gradlew publishToMavenLocal` to install artifacts to your Local Maven Repository.

## Changing code/javadoc

As you edit, run `./gradlew :spotlessApply` to reformat the code.

After updating .java files, use a command like this to update the static hosted generated files:

```
./gradlew javadoc && rsync -a --delete build/docs/javadoc/ docs/static/docs/api
```

Of course, watch for warnings from the javadoc build.
