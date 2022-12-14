# JSpecify Overall FAQ

Read the [Start Here](http://jspecify.org/docs/start-here) page first.

<a name="adopt-yet">

### Is now the time to adopt?

Not necessarily... but [maybe](adoption)!

<a name="yet-another">

### Why are you creating Yet Another jar of static analysis annotations?

This is the first one being created by consensus of tool and library owners. (You might have heard of JSR 305, but that project was abandoned without ever being released.)

For the first time, a group of tool and library owners are doing the hard work to agree on a very precisely defined set of semantics for Java nullness annotations, explained in our [javadoc](http://jspecify.org/docs/api/org/jspecify/annotations/package-summary.html). As long as tool support keeps improving, we think this artifact will become easy to recognize as the clear best choice for the annotations it includes.

This effort is also a key step on the journey toward an eventual Java language feature for declarative use-site nullness.

<!-- javax etc -->

<a name="checker-framework">

### Doesn't the Checker Framework already have the clearly most thorough solution for these problems?

Checker Framework is an amazing tool. You should check it out.

Its design goal is to provide *sound* analysis: the nullness checker will guarantee that no `NullPointerException` can "possibly" happen at runtime, as long as its rules are followed. The cost of such a splendid guarantee is paid in some combination of (a) complexity, (b) migration difficulty, and (c) false positive rate.

Which is all fine! But we're trying to create lowest-common-denominator semantics that can be shared by all tools, all libraries, all applications, all developers. It would be hard for all of these and all of *us* to converge on the aggressive CF approach. We believe that most -- not all! -- users would rather use a tool that risks *some* false negatives in order to provide a smoother experience.

The [EISOP Framework](https://eisop.github.io/) is a fork of the Checker Framework that will support both *JSpecify* semantics and (by adding additional CF-specific annotations to your code) the full Checker Framework feature set as well. JSpecify's goal is to make sure these two layers can work together in harmony.

<a name="why-better">

### Why do you think your annotations are better in general?

Well, we think it matters that your code will get to depend on something tool-independent, and that is actually released (as we promise ours will be!).

You'll encounter many fine-grained questions over whether to annotate your code this way or that, and we're providing authoritative answers for those questions, many of them directly in the [Javadoc](https://jspecify.dev/docs/api/org/jspecify/annotations/package-summary.html). And we think that matters too.

OpenJDK is a member of our group, and if Java ever one day has null-aware types, the JSpecify standard will be the only reasonable starting point to base on.

<a name="still-yet-another">

### Still, all that will happen is that yours goes onto the long list each tool recognizes.

We're looking at the long arc. Again, our annotations will be the only tool-neutral, library-neutral, everything-neutral set that's been released. And we're putting a lot of work into them and their documentation. We don't think it will be long before most *code* prefers to depend on our annotations -- which can't do them any harm, since at worst they'll just be on every tool's list as the question implies.

That tool might not be running our conformance tests yet, let alone passing them. But at least we have had the owners of several high-profile nullness analysis tools involved since early on, so we know that they are working on getting there at some point. (If that doesn't include your tool, we'd love to hear from you.)

As more code starts using our annotations, it at least creates incentives that point in the right direction. For example, a library user will file an issue to a library about how some API in that library is annotated. When in doubt, they and the library owner can refer to the JSpecify documentation (including the javadoc immediately on the annotation in question) to settle what to do. If either party says "but that makes my tool do something bad", then in some cases they'll take the logical step of filing a bug against that tool. The recipient of that bug would might sooner or later recognize that they have more interest in adhering to a standard than in regularly fighting this fight. If they don't like what they're having to do they will file bugs at *us*. Etc.

None of this is proof that everything will go quickly and smoothly! But there will be a natural path toward getting there, that doesn't seem counter to anyone's innate interest. Sounds like a good start.

<a name="google">

### Why is Google driving this effort?

Hello. Google here.

The short answer is that we became aware of the value of solving this problem, and were able and willing to invest in it.

We use static analysis very aggressively in our internal projects. We also have `NullPointerException`s very aggressively in our internal projects. This seems unfortunate, so we began hatching a scheme to roll out nullness analysis to our entire codebase. But that means we would need lots tools to all agree on the same semantics.

Plus, we have an extremely interdependent codebase, with individual pieces of that puzzle increasingly adopting Kotlin. This means a lot of calls back and forth across that gap, with nullness information being lost in both directions.

We've been leading the project, but we serve at the pleasure of the other members. If they were to lose confidence in our leadership -- that we are running the project responsibly and by consensus -- they can agree to put the project under new governance, and we'd have no reason to stand in their way.

<a name="retention">

### Why do your annotations all have runtime retention?

They can be useful for some runtime use cases, and we have no interest in preventing that.

We're aware that some toolchains have trouble of various kinds with runtime-retention annotations. But we don't think it makes sense to completely remove support for other use cases in response. Perhaps these tools can be improved. Or perhaps the toolchain can alter our jar
to downgrade the retention, or alter jars built against it.

At the very worst, we could provide a second artifact with class-retention equivalents in a package like `org.jspecify.annotations.classretention`. We don't expect to need to do even this, but it's an option.

<a name="just-nullness">

### Is all this just about `null`?

We have plans to go further; we just picked the hardest thing to do first. (Note: not recommended.) We have jotted some notes in
[long term roadmap](long-term-roadmap) but have been quite focused on what's in front of us.

### Why isn't Eclipse IDE/JDT a member?

They're [invited](https://github.com/eclipse-jdt/eclipse.jdt.core/issues/390)! If you know someone who might want the job, please point them there. If you're a passionate Eclipse user who's interested in nullness analysis, please [chat with us](mailto:jspecify-dev@googlegroups.com).

### Why isn't Xyz a member?

We're open to it. Please ask us by [email](mailto:jspecify-dev@googlegroups.com); we might need to reach out to them, or reach out again.

<a name="nullness">

### I have more questions about the nullness features

[Nullness Design FAQ](https://docs.google.com/document/d/1H3TdqjRZQiGEP7ZePLpTnbYxj9s5hJAn9sp6eOiuj_c/preview)


*Page content endorsed by: @kevinb9n (author),*
