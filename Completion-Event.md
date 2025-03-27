The purpose of a Completion Event is to make it easy to handle conditional logic or to simplify a State Activity by splitting it across one or more Real States.

In the first use case you might have an action like this:

```
too hot?
    initiate cooling -> : sit comfortably -> me
```

In the action language above we evaluate an input scalar flow named `too hot` and signal one of two possible events to self. Presumably, each of these self directed events triggers a Transition to a different Real State where appropriate action is taken.

For this logic to work correctly, no arriving Signaled Event should be processed until completing our logic. So if a `disable cooling` event were to be signaled from somewhere and available after we complete the State Activity, we would first resolve the conditional logic by selecting the self directed event and transitioning to any destination state first.

Another use case simply splits a big state into two smaller states like so:

```
// various actions of the first state here and then...
finshed the first part -> me
```

Here a number of actions are processed and then we send a self directed event so that we can move on to the next State where we either continue with more actions or, and this is fairly common, simply land on a state where we just wait.

A distinction has historically been made in Shlaer-Mellor between the handling of self directed and non-self directed events. It has always been understood that any self directed event will be processed before any non self directed event.

But the self vs. non-self naming has let to much confusion in a number of edge cases.


These are the ONLY intended use cases for self directed events.

Now consider a case where an instance supplies an explicit [[Delivery Time]] on an event sent to itself. This event will be dispatched as a Non Self Directed Event, since it should be treated like any non-self directed event.

### Identifiers
1. ID + State Machine + Domain
2. Order + State Machine + Domain

### Attributes

#### Order

It should be rare, and perhaps non-sensical for there to be more than one Self Directed Event pending for the same State Machine. But if there are, they should be processed in sequence, regardless of implementation.

We can imagine, for example, executing multiple Signal Actions in the same State Activity. This would result in multiple pending Self Directed Events. It is unclear that there is any productive use case for this scenario, yet, there is no formal statement in the Shlaer-Mellor methodology forbidding this scenario.

**Type:** Ordinal, based on Positive Integer