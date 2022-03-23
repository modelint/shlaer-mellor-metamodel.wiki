A Delegated Event is defined on a Class that participates as a Superclass in at least one Generalization.

From there, the Event is delegated through each Generalization to each of its Subclass Lifecycle State Models. Each delegation path leads to a _forwarded event_.

This idea is illustrated with an example below:

[[images/event-subsystem/forwarded-event-10.png]]

Let’s start with a Polymorphic Event Specification such as `Banking:Account:Close()` using the format `<domain>:<class>:<event>` for this discussion.

This specification defines a Delegated Event with the same name. At this point one Subclass Destination must be defined for each Subclass to guarantee that an occurrence of `Close()` will be handled regardless of which Subclass happens to be instantiated. These destinations are `Account:Savings:R1:Close():Banking` and `Account:Checking:R1:Close():Banking`.

Each Forwarded Event then re-addresses the Delegated Event to a Forwarded Event on the Subclass, `Savings:Close():Banking` and `Checking:Close():Banking`, respectively.

---

Having established a Subclass Destination, it is necessary to define an Event on that Subclass representing a kind of forwarding address. A _forwarded event_ is created on a Subclass as a result of delegation from some event defined on a Superclass.

A Forwarded Event may or may not be further delegated.

It helps to think about the process of event definition starting from an original Polymorphic Event Specification. The specification tells us the name of the event and defines its signature.

The first thing we do is define a root Delegated Event on some Superclass. Then we establish a Subclass Destination for each Subclass. For each of those Subclasses we define a Forwarded Event which is either a final effective event or another Delegated Event. If we define a Delegated Event, the process repeats until all Forwarded Events are Forwarded Effective Events. By 'effective' we mean that the Event has responses defined for it on a Lifecycle State Model and is not further delegated.