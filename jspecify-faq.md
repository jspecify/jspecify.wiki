# JSpecify Overall FAQ

Read the [Start Here](http://jspecify.org/docs/start-here) page first.

<a name="adopt-yet">
<a name="adopt-yet-internal">

### Should my *internal* codebase adopt these annotations now?

As of 0.3, it's now *extremely unlikely* we would change any of the four annotation interfaces in any incompatible way (that actually breaks your build). So switching to them from your current ones, or adopting them anew, couldn't really hurt much. It's a slight problem that users who click through to our Javadoc will see some very specific claims that their tools won't *fully* support yet. But your current annotations don't go into that level of detail in the first place, and the details provided in ours will probably help more than harm, despite being occasionally "incorrect" with respect to the tools.

<a name="adopt-yet-library">

### Should my *library* adopt these annotations now?

Here, a "library" means any API with dependents (clients) you can't just fix yourself. This could be an internal API with a few too many users, or a publicly released API with basically any users at all.

**If you support Kotlin callers**, you won't be able to use JSpecify 0.3+ until they can upgrade to Kotlin version **1.8.20** -- which is not quite even out yet! The downside is that later upgrading *past* 0.2 will require changing your imports (to `org.jspecify.annotations`). This might not be worth it when you can just keep doing what you're doing a little longer.

Otherwise, don't use version 0.2.

The question is: can you expect your users (those who care about nullness analysis!) to be using only tools that at least *recognize* JSpecify annotations in their long lists of accepted types (or can be configured to do so)? (TODO: list them) If you can't expect that yet, then of course switching now would break them.

Once you feel you can, then similar considerations as in the preceding section apply.

### But is this safe, when your specification will keep shifting from now until 1.0?

The heart of our project has been to nail down the *meanings* of the annotations with great precision, so you can annotate without regard to which tools will be used. It is in *this* sense that the JSpecify standard **will** continue evolving until 1.0.

The second source of instability is that your analysis tools will each be progressing toward JSpecify conformance on widely varying schedules. 

If you or your library's clients use nullness analysis "aggressively", you will periodically find that you need to change how you annotated some of your APIs. That said, this same problem probably exists no matter which actual JAR of annotations you're using.

### Why adopt now at all, then?

The main thing standing between us and 1.0 -- by far -- is collecting quality real-world feedback from the community! Feedback of the sort "I thought about this, and here's what I think" is perfectly acceptable, but "I *tried* this, and this is what happened" is far more helpful.

So, the more of you who are willing to take the small risks described, the sooner 1.0 will be here!

<a name="yet-another">

### Why are you creating Yet Another jar of static analysis annotations?

This is the first one being created by consensus of tool and library owners.
(You might have heard of JSR 305, but that project was abandoned without ever
being released.)

For the first time, a group of tool and library owners are doing the hard work
to agree on a very precisely defined set of semantics for Java nullness
annotations, explained in our
[javadoc](http://jspecify.org/docs/api/org/jspecify/annotations/package-summary.html).
As long as tool support keeps improving, we think our artifact will be easy
enough to recognize as the clear right choice for the annotations it includes.
This effort is also a key step on the journey toward an eventual Java language
feature for use-site nullness.

<a name="checker-framework">

### Doesn't checker framework already have the clearly most thorough solution for this problem?

Checker Framework is an amazing tool. You should check it out.

It design goal is to provide *sound* analysis: to guarantee that no `NullPointerException` can
"possibly" happen at runtime. The cost of such a splendid guarantee is paid in some combination of
(a) complexity, (b) migration difficulty, and (c) false positive rate.

Which is all fine! But we're trying to create lowest-common-denominator semantics that can be shared
by all tools, all libraries, all applications, all developers. It would be hard for all of these
to converge on the CF approach. Most (not all!) users would rather use a tool that risks *some*
false negatives in order to provide a smoother experience.

EISOP is a fork of checker framework that will support both JSpecify semantics and, by adding
in CF-specific annotations, the full checker framework feature set as well. Our goal is to make sure
the two layers can work together in harmony.

<a name="why-better">

### Why do you think your annotations are better in general?

We think it matters that your code will get to depend on something tool-independent − and that is
*actually released*, unlike `javax.annotation`.

<a name="still-yet-another">

### Still, all that will happen is that yours goes onto the long list each tool recognizes.

We're looking at the long arc. Again, our annotations will be the only tool-neutral, library-neutral, everything-neutral set that's been released. And we're putting a lot of working into them and their documentation. We don't think it will be long before most *code* prefers to depend on our annotations -- which can't do them any harm, since at worst they'll just be on every tool's list as the question implies.

That tool might not be running our conformance tests yet, let alone
passing them. But at least we have had the owners of several high-profile nullness
analysis tools involved since early on, so we know that they are working on
getting there at some point. (If that doesn't include your tool, we'd love to hear from you.)

As more code starts using our annotations, it at least creates
incentives that point in the right direction. For example, a library user will
file an issue to a library about how some API in that library is annotated. When
in doubt, they and the library owner can refer to the JSpecify documentation
(including the javadoc immediately on the annotation in question) to settle what
to do. If either party says "but that makes my tool do something bad", then in
some cases they'll take the logical step of filing a bug against that tool. The
recipient of that bug would might sooner or later recognize that they have more
interest in adhering to a standard than in regularly fighting this fight. If
they don't like what they're having to do they will file bugs at *us*. Etc.

None of this is proof that everything will go quickly and smoothly! But there
will be a natural path toward getting there, that doesn't seem counter to
anyone's innate interest. Sounds like a good start.

<a name="google">

### Why is Google driving this effort?

Because we care. We use static analysis *very* aggressively in our internal
projects. And we've been hatching a scheme to get nullness analysis rolled out to
as much of our (very large) internal codebase as possible, which means we need
various tools (and Kotlin) to all agree on the same semantics. 

We have been leading the project, but we serve at the pleasure of the other
members. If they were to lose confidence in our leadership, they could agree to
put the project under new governance.

<a name="retention">

### Why do your annotations all have runtime retention?

They can be useful for some runtime use cases, and we have no interest in
preventing that.

We are aware that some toolchains have trouble of various kinds with
runtime-retention annotations. But we don't think it makes sense to completely
remove support for other use cases to placate these tools.

Perhaps these tools can be improved. Or perhaps the toolchain can alter our jar
to downgrade the retention, or alter jars built against it.

At the very worst, we could in theory provide an alternative artifact with
class-retention equivalents (which would have to live in a different Java
package).  We don't expect to need to do this, but we would sooner do it than
remove runtime retention from the main artifact.

<a name="just-nullness">

### Is all this just about `null`?

We have plans to go further; we just picked the hardest thing to do first. See
[long term roadmap](long-term-roadmap).

### Why isn't Eclipse IDE/JDT a member?

They're [invited](https://github.com/eclipse-jdt/eclipse.jdt.core/issues/390)! If you know someone who might want the job, please point them to that.

### Why isn't Xyz a member?

Please ask us by [email](mailto:jspecify-dev@googlegroups.com); we might need to reach out to them, or reach out again.

<a name="nullness">

### I have more questions about the nullness features

[Nullness design FAQ](https://docs.google.com/document/d/1H3TdqjRZQiGEP7ZePLpTnbYxj9s5hJAn9sp6eOiuj_c/preview)


*Page content endorsed by: @kevinb9n (author),*
