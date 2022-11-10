Here we have notes about how to handle situations where it is tough to tell which of `@Nullable` or `@NonNull` applies.

## The "poly-null" case

See [PolyNull](polynull).

## The `findViewById` case

Sometimes called the `Map.get` case.

TODO; for now see [issue 71](../issues/71).

## The `parseInt` case

This is a method that definitely throws upon `null` input, but throws the same kind of exception as for other invalid inputs. A well-known example is `Integer.parseInt(String)`, which throws `NumberFormatException` whether the input is `"foo"` or `null`.

Certainly this method has no desire to welcome `null` in, and the meaning of `@Nullable` has nothing whatsoever to do with exception types. So by all logic, the parameter type is clearly *non-null*.

But annotating "correctly" does not *always* produce the best outcomes for users!

When calling a parsing method, you either have trusted input, or untrusted input. "Trusted" means you are sufficiently confident it will parse correctly; of course that must implicitly mean you are also confident it will be non-null!

Processing untrusted input looks like this:

```java
try {
  return Integer.parseInt(input);
} catch (NumberFormatException e) {
  return "ERR"; // or some other handling
}
```

... whereas processing trusted input looks like this:

```java
return Integer.parseInt(input);
```

To use the "trusted" pattern falsely (when the data isn't so trustworthy) is considered "programmer error".

The first thing to notice is that there's really nothing wrong with either code; there's no bug here.

Let's look at what happens if `parseInt`'s parameter is non-nullable, but `input` is some *nullable* expression. To pass nullness analysis, in *either* case the line `return Integer.parseInt(input)` must change to either

```java
Integer.parseInt(requireNonNull(input));
```

... or, to preserve the former behavior and avoid an unnecessary check:

```java
@SuppressWarnings("nullness")
int result = Integer.parseInt(input);
return result;
```

Neither of which is pleasant. But there was already nothing wrong with the code. Neither change really helps anyone or anything, so the finding was a false positive.

What if the `parseInt` parameter is instead marked nullable? Then the code we showed first can continue to be used just as it was. There is no finding and no false positive. What about false negatives? Well, the untrusted case will be handled just fine at runtime. But since `input` is a nullable expression, there's a good chance it does have some risk of being null, and we missed out on giving a signal to the "trusting" programmer that they might be a little too trusting in this case.

Considering the incidence and severity of all the false positives from the non-null parameter, and the incidence and severity of the false negatives from the nullable parameter, which seems more damaging overall? Answering that question should be a useful guide to which way you should annotate the method.

## The "something has already gone wrong" case

You own a library API. A particular type usage in that API's member signatures includes null only in *exceptional* scenarios, that your clients *should* never find themselves in according to the API's broader contract. (Whether that contract is enforced or even enforceable.)

In these cases, “something has already gone wrong” (it might not be this client’s fault, but it doesn’t matter). Notice this is *not* the “[Map.get case](71)”.

Now if this were an analogous question of choosing a *root type*, there is no freedom; javac forces us to use the more general type. But our case is much more like parameterized types; we as well can suppress warnings, so we do have the flexibility to decide between the lesser of two evils:

* The type can be **technically over-specific** (non-null).
* The type can be **over-general in practice** (nullable).

### Splitting the cases

The consequences of each option depends on how the type is being used:

* A **provided type** (where values flow out from a library to its clients)
* An **accepted type** (where values flow into a library from its clients)
* (I’ll disregard “inout” types here, as they should be rare and they have much bigger problems.)

**TODO: a good example of each case**

#### Case 1: provided type

Should you make this provided type:

* "technically over-specific"? (non-null)
    * General consequence: in the errant case, can cause [null pollution](283) in the client. An immediate defensive null check would catch it, but nothing would prompt the user to do that.
    * Consequence to Kotlin client: in the errant case, at least that runtime null check will happen, so we “fail faster” and more consistently.
* "over-general in practice"? (nullable)
    * General consequence: well-behaved clients suffer “type dullening” (like happens when calling a polynull method without polynull support). To reassert non-nullness they must suppress a finding, or make an unnecessary-feeling runtime check.
    * Consequence to Kotlin client: same, but that first remedy is impossible; happily, the second remedy is super easy (`!!`).

#### Case 2: accepted type

Should you make this accepted type:

* "technically over-specific"? (non-null)
    * General consequence: in the errant case, the client would have to suppress a finding in order to pass `null` to the library.
    * Consequence to Kotlin client: that's impossible, so there is simply no way to do this, short of altering the library jar!
* "over-general in practice"? (nullable)
    * General consequence: well-behaved clients may *accidentally* send `null`, which we can only hope is rebuffed at runtime.
    * Consequence to Kotlin client: same


*Page content endorsed by: @kevinb9n (author),*
