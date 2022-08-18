A Table Flow is defined as a relational variable or, ‘relvar’. This is a variable that takes a relation as its value.

A relation is defined as having a header with zero or more attribute:type pairs and a body consisting of zero or more
tuples such that each tuple supplies a value corresponding to each attribute:type pair in the header. A relation is
often visualized as a table with a relvar visualized as just the table header.

An Instance Flow is really just a special type of Table Flow where the relvar must be defined by a primary
Identifier.

Unlike an Instance Flow, a Table Flow relvar is typed by any combination of Table Attributes and Types. A Table
Attribute may or may not correspond to any given class Attribute.

### Identifiers
1. ID + Activity + Domain

### Attributes

#### Tuple

If true, this Table Flow is constrained to have a cardinality of 0 or 1. In other words, it may consist of at most 
one row.

**Type**: Boolean