A Restrict Action determines which instances in a Class or tuples in a Table will be selected by applying a set of criteria to each tuple. Each *criterion* is a comparison on some Attribute in the Class or Table Attribute in the Table.

Here is an example instance selection consisting of two criteria:

    Aircraft(Speed > max speed, ^+Altitude)

One Criterion compares the `Aircraft.Speed` Attribute against a Scalar Flow labled as `max speed`. This is a Comparison Criterion.

The other is a Ranking Criterion which chooses all tuples with the highest value of the `Aircraft.Altitude` attribute.

The two criteria are AND'ed together to define a predicate expression in the Restrict Action.

### Identifiers
1. ID + Restrict action + Activity + Domain

### Attributes
#### ID
A number unique within the Restrict Action that does not imply any ordering (1, 2, 3...)

*Type:* Criterion ID, based on Nominal