A Select Action takes an input Non Scalar Flow and applies criteria to yield an output of filtered instance references. (See [[R876]] for an explanation of how this applies when the input is a Relation Flow).

Often this input is the output of some other Action. But we often perform a selection on the entire population of some Class. The _class accessor_ Action produces the required input for our Selection Action.

Specifically, for a given Class, an Multiple Instance Flow is output which conveys a set of instance references to the entire population of that Class. This output can be the input to a Select Action that applies selection criteria to the entire population of a Class.

### Identifiers
1. Class + Activity + Domain
2. Output flow + Activity + Domain

#### 1
A Class is or is not Accessed within a given Activity
#### 2
A Class Accessor outputs a single Multiple Instance Flow

### Attributes

No non-referential attributes.