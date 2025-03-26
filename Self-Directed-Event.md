### Identifiers
1. ID + State Machine + Domain
2. Order + State Machine + Domain

### Attributes

#### Order

It should be rare, and perhaps non-sensical for there to be more than one Self Directed Event pending for the same State Machine. But if there are, they should be processed in sequence, regardless of implementation.

We can imagine, for example, executing multiple Signal Actions in the same State Activity. This would result in multiple pending Self Directed Events. It is unclear that there is any productive use case for this scenario, yet, there is no formal statement in the Shlaer-Mellor methodology forbidding this scenario.

**Type:** Ordinal, based on Positive Integer