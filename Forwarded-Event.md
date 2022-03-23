A Delegated Event is defined on a Class that participates as a Superclass in at least one Generalization.

From there, the Event is delegated through each Generalization to each of its Subclass Lifecycle State Models. Each delegation path leads to a _subclass destination_.

This idea is illustrated with an example below:

[[images/event-subsystem/subclass-destination-10.png]]

Let’s start with a Polymorphic Event Specification such as `Banking:Account:Close()` using the format `<domain>:<class>:<event>` for this discussion.

This specification defines a Delegated Event with the same name. At this point one Subclass Destination must be defined for each Subclass to guarantee that an occurrence of `Close()` will be handled regardless of which Subclass happens to be instantiated. These destinations are `Account:Savings:R1:Close():Banking` and `Account:Checking:R1:Close():Banking`.

Each Subclass Destination then re-addresses the Delegated Event to a Forwarded Event on the Subclass, `Savings:Close():Banking` and `Checking:Close():Banking`, respectively.

Since Event.ID’s are generated separately for each State Model, the fact that the value 1 has been selected for both the 1:Account:Banking and 1:Checking:Banking Events is mere coincidence.  In fact, the example was purposely contrived this way to clarify that potentially confusing point!