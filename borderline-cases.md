Here we have notes about how to handle situations where it is tough to tell which of `@Nullable` or `@NonNull` applies.

## The "poly-null" case

See [PolyNull](polynull).

## The `findViewById` case

Sometimes called the `Map.get` case.

TODO; for now see [issue 71](../issues/71).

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