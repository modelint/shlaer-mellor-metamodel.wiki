Consider three polymorphic events A, B, and C each conforming to the same Polymorphic Event Specification. All three events share the same name and Event Signature.
These events are defined on a Generalization G consisting of one Superclass and two Subclasses.

Now let's say that A is defined on the Superclass with B defined on one Subclass and C on the other.

Since A is defined on a Superclass, it must delegate to the B and C events. In other words, a signal addressed to A will be forwarded to either B or C depending on how G is instantiated.



A Polymorphic Event Specification defines the name and signature of multiple polymorphic Events distributed throughout one or more Generalizations. All such Events will share the same name and signature, but be defined on different Classes. Only one of these Events precedes all delegation since it will be defined on a Superclass that is not the Subclass of any Generalization where 

Only one of these Events initiates the process of delegation.

The most general of these Events will be defined on some Superclass and no other polymorphic events will have delegated to this 

The most general of these Events will be defined on the highest level Superclass. This event won't have been delegated to from any other Event.

In the bank account example, the `Open` and `Close` events associated with the Account Superclass are Root Delegated Events. This is because the Account class does not play a Subclass role in any Generalization, but more importantly