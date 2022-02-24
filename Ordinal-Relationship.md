An ordinal relationship is just like an asymmetric reflexive Binary Association since it also has two perspectives.

In the example below, OR1 is formalized by the Height and Tower stack attributes. Increasing values of Height are unique within a Tower Stack (separate vertical unit of a Building)

[[images/relationship-subsystem/ordinal-relationship-10.png]]

Instead of using referential attributes, an ordinal relationship uses a relational operation that selects all floors higher than a given floor and then chooses the lowest value in that subset effectively gives us the next highest floor.

Traversal in one direction or the other requires the relationship name and either the next ascending or descending value as indicated by the perspective name.

    next highest floor .= my floor/OR1/higher

### Identifiers
1. Rnum + Domain

### Attributes

#### Ascending perspective

The meaning of increasing values is described by this perspective.

For example `higher` in the context of the elevator example above is associated with increasing `Height` values.

**Type:** Phrase Name, based on Name

#### Descending perspective

The meaning of decreasing values is described by this perspective.

For example `lower` in the context of the elevator example above is associated with decreasing `Height` values.

**Type:** Phrase Name, based on Name