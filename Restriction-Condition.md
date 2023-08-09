The relational RESTRICT operation evaluates a predicate on each tuple in a relation. That predicate will yield a true or false result for each tuple. The output relation consists of those tuples that evaluated with the true result.

A *restriction condition* defines a predicate that can be applied to either a set of tuples or a set of instances depending on [[R1152]].

The Restriction Condition consists of a set of criteria of various types (equivalence, comparison, ranking, ...?) all assembled into a predicate expression.

### Identifiers
1. ID + Activity + Domain

### Attributes
#### ID
Either a Select or Restrict Action ID

**Type:** Action ID, see [[Action]]

#### Expression
Consider the following example:

**Type:** Predicate, based on String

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