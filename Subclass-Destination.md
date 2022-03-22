A Delegated Event is defined on a Class that participates as a Superclass in at least one Generalization.

From there, the Event is delegated through each Generalization to each of its Subclass Lifecycle State Models. Each delegation path leads to a _subclass destination_.

This idea is illustrated with an example below:

[[images/event-subsystem/subclass-destination-10.png]]

Let’s start with a Polymorphic Event Specification such as `Banking:Account:Close()` `<domain>:<class>:<event>`

It defines a Delegated Event with the same name.  Note that the 1 is an Event ID value whereas the 4 in A4 is an Event Specification.Number value.  Only the latter should appear on a statechart.  (See the Event.ID attribute description to see why this distinction is necessary).  At this point one Delegation Path must be defined for each Subclass to guarantee that an occurrence of *A4: Close() will always be handled.  These are 1:Account:Savings:R1:Banking and 1:Account:Checking:R1:Banking.  Each Delegation Path then spawns a distinct Inherited Event on the associated Subclass’s Lifecycle State Model, 26:Savings:Banking and 1:Checking:Banking, respectively.  Since Event.ID’s are generated separately for each State Model, the fact that the value 1 has been selected for both the 1:Account:Banking and 1:Checking:Banking Events is mere coincidence.  In fact, the example was purposely contrived this way to clarify that potentially confusing point!