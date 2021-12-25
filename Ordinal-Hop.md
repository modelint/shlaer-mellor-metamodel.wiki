An Ordinal Hop is just like an Asymmetric Circular Hop since it also has two Perspectives.

[[images/ordinal-hop-10.png]]

OR6 is formalized by the Height and Tower stack attributes. Increasing values of Height are unique within a Tower Stack (separate vertical unit of a Building).

Instead of using referential attributes, an Ordinal Relationship uses a relational operation that selects all floors higher than a given floor and then chooses the lowest value in that subset to obtain the next highest floor.

Traversal in one direction or the other requires the relationship name (Rnum) and either the next ascending or descending value as indicated by the Perspective.

This traversal can be expressed in Scrall like so:

    next highest floor .= my floor/OR1/higher

### Identifiers
1. **Number** + **Path** + **Domain**

### Attributes

No non-referential attributes
