A Dispatched Event that is not produced by a Signal Action different instance or State Machine is a Non Self Directed Event.

If the State Machine is an Assigner, this includes any Dispatched Event signaled by any source external to the Single Assigner.  Since a Single Assigner is defined on an Association, external sources include all Methods and all other State Machines.

In the case of a Lifecycle, this includes all Methods not called by the Instance's state machine.

### Identifiers
1. ID + State machine + Domain

### Attributes

No non-referential attributes.