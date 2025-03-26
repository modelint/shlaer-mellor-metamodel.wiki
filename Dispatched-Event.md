Whereas an [[Event]] defines something that can potentially happen, a *Dispatched Event* is the actual occurrence of the Event directed at some State Machine. Thus a Dispatched Event is an Event that happened.

### Identifiers
1. ID + State machine + Domain

### Attributes

#### Arrival time

The time at which this Dispatched Event happened, not when it is later selected for processing. Thus we set the time value upon creation of the Dispatched Event and do not adjust it later.

**Type:** Time