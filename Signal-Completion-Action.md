This type of Send Signal Action sends a signal that triggers an occurrence of a [[Completion Event]].

A [[Send Signal Action]] that sends a non-delayed signal to itself (either an instance of a [[Lifecycle]], a [[Single Assigner]], or a partition of a [[Multiple Assigner]] [[State Model]]) is a _signal completion action_.

Within the Shlaer-Mellor community, this is classically referred to as an 'event to self'. There is, however, some nuance to consider. A delayed Event to self is handled like any other interaction Event. Non-delayed self directed Events are a bit special in that they represent the completion of an Activity such that a Transition out of the enclosing State is effected as soon as the Activity completes without any chance that any other Event will be processed first.

Since we know the destination of a self directed event based on where it is emitted, there is no need for a destination Instance Flow to be specified.

### Identifiers
1. ID + Activity + Domain

### Attributes

No non-referential attributes.