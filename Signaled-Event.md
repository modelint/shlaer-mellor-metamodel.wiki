A Signaled Event is a Dispatched Event directed at a single State Machine.

Signaled Events are not queued or prioritized in any way even though multiple Signaled Events may be pending for the same State Machine at a given point in time.

Typically a Signaled Event originates from a State Activity in some other State Machine, Method, or injected via a bridge to another Domain. Nonetheless it is still possible for a State Machine to direct a Signaled Event to itself. One way to do this is to send a delayed event to self.

### Identifiers
1. ID + State machine + Domain

### Attributes

#### Arrival time

The time at which this Dispatched Event happened, not when it is later selected for processing. Thus we set the time value upon creation of the Dispatched Event and do not adjust it later.

**Type:** Time
