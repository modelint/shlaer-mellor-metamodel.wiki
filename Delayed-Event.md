An Event can be signaled such that it is dispatched no earlier than a specified time.

### Identifiers
1. State machine + Event + State model + Domain

This identifier ensures that the same Event may not be delayed for the same State Machine more than once at a time.

### Attributes

#### Delta

The amount of time to wait before the next earlier delayed event. If this is the, or one of the events to be dispathced next, they will all share a delta of 0. When the [[Executing Modeled Domain]]s timer goes off, all 0 delta Delayed Events will be dispatched and any new earliest events will have their deltas set to zero.


**Type:** Duration -> Rational