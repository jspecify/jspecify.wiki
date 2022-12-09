## Should my *internal* codebase adopt these annotations now?

As of 0.3, it's now *extremely unlikely* we would change any of the four annotation interfaces in any incompatible way (that actually breaks your build). So switching to them from your current ones, or adopting them anew, couldn't really hurt much. It's a slight problem that users who click through to our Javadoc will see some very specific claims that their tools won't *fully* support yet. But your current annotations don't go into that level of detail in the first place, and the details provided in ours will probably help more than harm, despite being occasionally "incorrect" with respect to the tools.

## Should my *library* adopt these annotations now?

Here, a "library" means any API with dependents (clients) you can't just fix yourself. This could be an internal API with a few too many users, or a publicly released API with basically any users at all.

**If you support Kotlin callers**, you won't be able to use JSpecify 0.3+ until they can upgrade to Kotlin version **1.8.20** -- which is not quite even out yet! The downside is that later upgrading *past* 0.2 will require changing your imports (to `org.jspecify.annotations`). This might not be worth it when you can just keep doing what you're doing a little longer.

Otherwise, don't use version 0.2.

The question is: can you expect your users (those who care about nullness analysis!) to be using only tools that at least *recognize* JSpecify annotations in their long lists of accepted types (or can be configured to do so)? (TODO: list them) If you can't expect that yet, then of course switching now would break them.

Once you feel you can, then similar considerations as in the preceding section apply.

## But is this safe, when your specification will keep shifting from now until 1.0?

The heart of our project has been to nail down the *meanings* of the annotations with great precision, so you can annotate without regard to which tools will be used. It is in *this* sense that the JSpecify standard **will** continue evolving until 1.0.

The second source of instability is that your analysis tools will each be progressing toward JSpecify conformance on widely varying schedules. 

If you or your library's clients use nullness analysis "aggressively", you will periodically find that you need to change how you annotated some of your APIs. That said, this same problem probably exists no matter which actual JAR of annotations you're using.

## Why adopt now at all, then?

The main thing standing between us and 1.0 -- by far -- is collecting quality real-world feedback from the community! Feedback of the sort "I thought about this, and here's what I think" is perfectly acceptable, but "I *tried* this, and this is what happened" is far more helpful.

So, the more of you who are willing to take the small risks described, the sooner 1.0 will be here!
