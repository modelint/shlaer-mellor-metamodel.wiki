For any given External Signal Action and an associated External Signature, each Parameter must be provided with a value from some Data Flow.

An External Signal Parameter represents the flow of data into a required Parameter.

Constraint: There is an important constraint in that the Type of the Data Flow must match that of the Parameter.

### Identifiers
1. Signal action + Activity + Domain + Parameter + Signature
2. Flow + Activity + Domain

The first identifier represents the pairing of an External Signal Action with a required Parameter.

The second identifier is simply the Data Flow providing the value. It suffices as an identifier since exactly one Data Flow must be specified, so we can use that flow's ID also.

### Attributes

No non-referential attributes.