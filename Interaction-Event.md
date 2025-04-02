An Interaction Event is a Dispatched Event directed at a single State Machine.

Interaction Events are not queued or prioritized in any way even though multiple Interaction Events may be pending for the same State Machine at a given point in time.

Typically an Interaction Event originates from a State Activity in some other State Machine, Method, or injected via a bridge to another Domain. Nonetheless it is still possible for a State Machine to direct an Interaction Event to itself. One way to do this is to send a delayed event to self.

### Identifiers
1. ID + State machine + Domain

### Attributes

#### Arrival time

The time at which this Interaction Event happened, not when it is later selected for processing. Thus we set the time value upon creation of the Signaled Event and do not adjust it later.

**Type:** Time
