Something that can happen and can be detected on a given State Model is defined with an _event specification_. An occurrence of an Event Specification may be handled locally, on the State Model in which it is specified, or, only in the case of a Lifecycle Statechart, delegated to a Subclass’s State Model.

### Identifiers
1. Name + State model + Domain

### Attributes

#### Name

The meaning of an Event is conveyed by its name. Example Events for an `elevator door` lifecycle might be `Open requested`, `Cabin arrived`, etc.

**Type:** Event Name based on String
