A parameter is a variable in the sense that it has a name, a type, and can be assigned some value

This kind of variable is associated with a delivery mechanism such as a Method or Event Specification. A corresponding invocation will require that some value of the appropriate type be specified for each required parameter.

A State Model Parameter is a parameter defined exclusively for delivery by an Event as input required by some State.

Given a State Model, we can define any number of State Model Parameters that may be associated both with Event Specifications and State Signatures.

We need to enforce the constraint that any Event causing a Transition into the same State must deliver the same required set of parameters as input to that State.

To support this constraint, we first define our State Model Parameters as components of the State Model. Next, for any given State, we assign some subset of those State Model Parameters to that State's State Signature.

Any Event triggering a Transition into this State must supply the same set of State Model Parameters as defined in the target State Signature.

### Identifiers
1. Name + State model + Domain

### Attributes

### Name

A name that describes the purpose or usage of this State Model Parameter.

**Type:** Parameter Name, based on Name

#### Type

Name of the set of possible values that can be assigned to this State Model Parameter.

**Type:** Type Name, based on Name