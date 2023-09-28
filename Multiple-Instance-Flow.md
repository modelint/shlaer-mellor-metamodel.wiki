This is an Instance Flow whose cardinality may be any positive integer. Any Action taking such a flow as input then expects zero, one or many instances.

### Identifiers
1. ID + Activity + Domain

### Attributes

#### Class accessor

A Select Action takes an Instance Flow as input and then filters out the instances of interest. This input is often the result of some upstream Action. But a Select Action may also operate on the entire populate of some Class. We could define a new Action named, say, 'Class Accessor' which, given the name of some Class outputs the entire population in a Multiple Instance Flow and then pipe that as input to the Select Action.

**Type:** Boolean