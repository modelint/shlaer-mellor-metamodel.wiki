The name and set of parameters delivered with an Event are established by an _event specification_.

For Monomorphic (non polymorphic) Events, the specification of an Event is fairly simple. In fact, were it not for Polymorphic Events, we wouldn't need to separate out the event and specification as separate concepts.

Something that can happen and can be detected on a given State Model is defined with an _event specification_. An occurrence of an Event Specification may be handled locally, on the State Model in which it is specified, or, only in the case of a Lifecycle Statechart, delegated to a Subclass’s State Model.

Where it not for polymorphic events, there would be no distinction between an Event Specification and an Event. We would just say 'Event' and keep things simple.

But things are not simple. A Polymorphic Event Specification is associated with multiple Events all having the same name

### Identifiers
1. Name + Subsystem element + Domain

### Attributes

#### Name

The meaning of an Event is conveyed by its name. Example Events for an `elevator door` lifecycle might be `Open requested`, `Cabin arrived`, etc.

**Type:** Event Name, based on Name
