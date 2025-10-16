An External Operation may defined a return value constrained by some Type.

Note that the Type cannot be a [[Class]] since the external domain has no knowledge of the internal structure of the calling Domain.

So it must be either a [[Scalar]] or [[Table]] Type.

*This constraint is not currently enforced in the metamodel, but it should be -LS 25-9-18*


### Identifiers
1. Operation + Domain

### Attributes

#### Name

A name that describes the purpose or meaning of the output. In the [Elevator Case Study](https://github.com/modelint/elevator/wiki), for example, the `Go to floor` External Operation outputs a boolean value indicating whether or not it is physically possible for the elevator cabin in motion to stop at the desired floor. Just knowing the type of the output, Boolean, doesn't tell us the meaning of the value. A name like `stopping`, for example, tells us that the output indicates whether or not the cabin will be stopping at the requested floor.

**Type:** Flow Name -> Name -> String