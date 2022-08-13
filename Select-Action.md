We use the term _select_ to refer to the selection of zero or more instances from a single Class's instance population.
The output of this action will always be an Instance Flow.

This is not to be confused with a relational restriction operation which takes a table as input and yields a table
flow. It need not operate on data characterizing an instance population.

The criteria consists of a cardinality and optional Selection Criteria. If the user does not supply any
cardinality, `ALL` is assumed. Thus, the minimal selection specification returns the set of all instances.

The Selection Criteria expression is constructed using an external predicate construction domain based an a subset of
the Class's attributes and a corresponding set of comparison scalar values.

### Identifiers
1. Action + Activity + Domain

### Attributes
#### Selection cardinality

By default, the `ALL` value is assumed. Thus all instances matching the Selection Criteria are selected. If no Selection
Criteria is provided, all instances are selected.

If a numeric cardinality is supplied, typically `1`, a maximum number of instances matching the Selection Criteria up to
this cardinality are returned. If cardinality of found instances is greater than the selection cardinality, only a
proper subset of those will be selected. If the number of found instances is less than the selection cardinality, all of
those that are found will be returned.

It is always possible that zero instances will be returned.

If the selection cardinality is `0`, the empty set will be returned.

**Type:** Cardinality, a positive integer greater or equal to zero or `ALL`