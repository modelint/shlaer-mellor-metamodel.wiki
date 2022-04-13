This is a primitive action that selects a subset of a single Class's instances based on some criteria.

The criteria consists of a cardinality and an optional filter expression. If the user does not supply any cardinality, `ALL` is assumed.
Thus, the minimal selection specification returns the set of all instances.

The filter expression is constructed using an external domain based an a subset of the Class's attributes and a corresponding set of comparison scalar values.
