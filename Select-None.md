Sometimes we want to select zero instances of some Class and we do this by specifying a zero cardinality on the Selection. Since no instances will be selected, a [[Class Restriction Condition]] is required.  On could be supplied, but it will be effectively ignored.

One such use case appears in the [Elevator Case Study](https://github.com/modelint/elevator/wiki) `Ping` method which must return zero instances of `Accessible Shaft Level` when there are no more requests pending for the associated `Cabin`.

Here is the relevant Scrall expression:

   =>> Accessible Shaft Level(0)  // Outputs the empty set for this class


### Identifiers
1. Action + Activity + Domain

### Attributes

No non-referential attributes