Should you adopt JSpecify annotations?

## Short answer

One day the short answer will be "yes, go for it!" But for now, the short answer is "you have to read the long answer".

## Should my *internal* (non-public) codebase adopt these annotations now?

(If your library has Kotlin clients, see the Kotlin section below instead.)

As of JSpecify 0.3, it's now *extremely unlikely* there will be any compilation-breaking change to the four annotation interfaces. We're not moving, renaming, or removing anything anymore. So once your tools recognize them at all, then switching probably couldn't hurt much.

True, your developers who click through to our Javadoc will see specific claims that their tools probably don't *fully* support yet. But the previous annotation docs don't go into that much detail at all, and the details in ours might help more than harm anyway.

## Should my *library* adopt these annotations now?

(If your library has Kotlin clients, see the Kotlin section below instead.)

Here, a "library" means any API with dependents (clients) you can't just fix yourself. This could be an internal API with a few too many users, or a publicly released API with basically any users at all.

Of course, it matters whether you have users who care a lot about nullness analysis (for example, have set their builds to break upon nullness conflicts). Not everyone does yet. But if so, those users will need to be using tools that at least *recognize* our annotations, or can be configured to do so.

The previous section of this page applies as well.

## What's the Kotlin situation?

JetBrains was a founding member of our group, and Kotlin has had some JSpecify support for a while. Kotlin could can call annotated Java code without getting the dreaded "platform types" back.

Unforunately, we finalized our package name in version 0.3, and you need Kotlin 1.8.20 or higher to recognize the new location. If you need to work with an earlier Kotlin, use our old package location `org.jspecify.nullness`. That won't stop working in the foreseeable future.

There are a few incompatibilities to be addressed, but it should work.

## Is this safe, when your specification will keep shifting from now until 1.0?

The heart of our project has been to nail down the *meanings* of the annotations with great precision, so you can annotate without regard to which tools will be used. In *this* sense the JSpecify standard **will** continue evolving until 1.0, which might concern you.

Your analysis tools will also be progressing toward JSpecify conformance on widely varying schedules. So if you or your clients use nullness analysis "aggressively", you might *periodically* have to make some annotation adjustments.

However, this same problem probably exists no matter which actual JAR of annotations you're using. So we don't believe it should represent a barrier to adopting the annotations.

## Why adopt now at all, then?

There's no rush, unless you're willing and able to test out our [reference checker](http://github.com/jspecify/nullness-checker-for-checker-framework). If you change to our annotations and semantics on a branch, it should be a relatively easy branch to maintain.

The main thing standing between us and 1.0 — by far — is collecting quality real-world feedback from the community. And while feedback of the sort "I thought about this, and here's what I think" is perfectly acceptable, "I *tried* this, and this is what happened" is far more helpful.

So, the more of you who are willing to take the small risks described, the sooner 1.0 will be here.

