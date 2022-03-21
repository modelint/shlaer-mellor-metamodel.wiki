A signal may be addressed to a Class playing the role of Superclass in one (typically) or possibly more Generalizations.

For example, the `Close` signal might be addressed to an instance of `Account` where the `Close` Event is defined.

But the `Close` Event may be polymorphic and not actually handled by any Lifecycle State machine in the `Account` Class.

This Event is instead passed on to the `Account` subclasses along each Generalization where `Account` is a superclass (only one in our example).

We can think of the `Close` Event combined with the Generalization like a postal forwarding address.

For each such Generalization, the corresponding Event may be deferred for possible processing by the Generalization's Subclasses. Such an Event is a _delegated event_.

We say 'possible processing' since the Event may be delegated further if a target Class playing a Subclass role also plays the role of a Superclass in some other Generalization.


### Identifiers
1. ID + Class + Domain

### Attributes

No non-referential attributes