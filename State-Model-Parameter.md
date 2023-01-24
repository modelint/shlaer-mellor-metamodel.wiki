A parameter is a variable in the sense that it has a name, a type, and can be assigned some value

This kind of variable is associated with a delivery mechanism such as a Method or Event Specification. A corresponding invocation will require that some value of the appropriate type be specified for each required parameter.

A State Model Parameter is a parameter defined exclusively for delivery by an Event as input required by some State.

Given a State Model, we can define any number of State Model Parameters that may be associated both with Event Specifications and State Signatures. We need to enforce the constraint that any Event causing a Transition into the same State must require the same set of parameters. To do this we first define our State Model Parameters as components of the State Model and then associate them both with Event Specifications and State Model Signatures.
