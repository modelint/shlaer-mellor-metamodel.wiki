The purpose of a Self Directed Event is to handle complex conditional logic using multiple sequential Real States.

Typically you might have an action like this:

```
too hot?
    initiate cooling -> : sit comfortably -> me
```

In the action language above we evaluate an input scalar flow named `too hot` and signal one of two possible events to self. Presumably, each of these self directed events triggers a Transition to a different Real State where appropriate action is taken.

For this logic to work correctly it is critical that no intervening Non Self Directed Event be selected prior to completing our logic and that means that we always process all Self Directed Events before processing any Non Self Directed Event.

Another use case simply splits a big state into two smaller states like so:

```
// various actions inserted here and then...
finshed the first part -> me
```

Here a number of actions are processed and then we send a self directed event so that we can move on to the next State where we either continue with more actions or, and this is fairly common, simply land on a state where we simply wait and do nothing.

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