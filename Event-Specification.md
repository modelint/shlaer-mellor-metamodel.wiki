The name and set of parameters delivered with an Event are established by an _event specification_.

For Monomorphic (non polymorphic) Events, the specification of an Event is fairly simple. Let's say we defined the Event 'Floor requested( Bank: Bank ID, Floor: Floor Name, Direction: Up Down )' in our elevator application



There is a one to one correspondence between a Monomorphic Event Specification and its application to a State Model as an Event. In fact, were it not for Polymorphic Events, we wouldn't need to separate out the event and specification as separate concepts.

One Polymorphic Event Specification applies to multiple

### Identifiers
1. Name + Subsystem element + Domain

### Attributes

#### Name

The meaning of an Event is conveyed by its name. Example Events for an `elevator door` lifecycle might be `Open requested`, `Cabin arrived`, etc.

**Type:** Event Name, based on Name
