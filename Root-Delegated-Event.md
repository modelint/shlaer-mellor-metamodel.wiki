Every Polymorphic Event Specification designates one Event, defined on a Superclass, that initiates the chain of delegation. This is the _root delegated event_.

Here's what this looks like in an example:

[[images/event-subsystem/root-delegated-event-10.png]]

In the example above, the Polymorphic Event Specification designates one Event one one Superclass as the Root Delegated Event.




Consider three polymorphic events A, B, and C each conforming to the same Polymorphic Event Specification. All three events share the same name and Event Signature.
These events are defined on a Generalization G consisting of one Superclass and two Subclasses.

Now let's say that A is defined on the Superclass with B defined on one Subclass and C on the other.

Since A is defined on a Superclass, it must delegate to the B and C events. In other words, a signal addressed to A will be forwarded to either B or C depending on how G is instantiated.

No event delegates to A since it is at the highest level. We consider A to be the _root delegated event_ since no event delegates to it.

Every Polymorphic Event Specification will designated one such Root Delegated Event to initiate the chain of delegation.

Let's consider all this in the context of a concrete example.