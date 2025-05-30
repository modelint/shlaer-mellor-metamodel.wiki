A Tuple Flow conveys a Relation populated by zero or one tuple.

Any Action, such as the the [[Extract Action]] that requires a tuple input must still verify that a tuple is present.

Certain Relational Actions such as [[Rank Restrict Action]] and [[Restrict Action]] are capable of outputting either a [[Table Flow]] or a Tuple Flow.

Care must be taken when defining an Activity that produces intermediate Tuple Flows. If for example, during runtime, a restriction that specifies a Tuple Flow output yields no tuple (zero tuples) the Action receiving the Tuple Flow as input may raise an exception.

So if zero is a possibility, the producer should output a Table Flow instead.

### Identifiers
1. ID + Activity + Domain

### Attributes

No non-referential attributes