The 'destination' for a Signal that asynchronously creates an instance of a Class isn't any element of the user's model. But every Signal has to go somewhere and we can imagine that the Class where the instance is created is a kind of destination. In reality, the destination is whatever construct is available inside the model execution environment that handles instance creation. But we don't have (or want) visibility into the model execution domain. So we can loosely characterize the target Class as the virtual signal destination.

### Identifier
1. Destination + Domain
2. Class + Domain

### Attributes

No non-referential attributes