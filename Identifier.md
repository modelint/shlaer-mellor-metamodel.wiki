“An Identifier is a set of one or more Attributes that uniquely distinguishes each instance of a Class.” [\[MB\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources)

We can clarify the concept of uniqueness further. Given a populated Class and a value for each Attribute of some Identifier of that Class, at most one Instance of that Class can be selected using that set of Identifier Attribute values.

[[images/identifier-10.png]]

An Identifier is not simply a means of locating an instance. Identity is a constraint that ensures that no two instances share certain values. To express a rule that two chess pieces may not be placed on the same square, for example, tag the attribute pair (rank, file) as an Identifier. 

[[images/identifier-20.png]]

### Identifiers
1. Number + Class + Domain

Identifiers are numbered uniquely within a Class.

### Attributes
#### Number

A Class’s Identifiers are numbered sequentially starting from one. By convention, a preferred Identifier is numbered first as {I} (one omitted on the class diagram).  Subsequent Identifiers are {I2}, {I3} and so on.  Identifier number one is, by default, but not necessarily, the target of any References.  In fact, each Identifier of a class is just as good as any other, from an analysis perspective and there is nothing special about a preferred identifier.

**Type:** ID Number I<n>, based on Nominal 