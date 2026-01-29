A relational RENAME operation takes an input relation with some attribute X and no attribute Y and produces an output relation with an attribute Y that replaces attribute X. The body of the output relation is identical to that of the input relation and the headers are identical with the exception that attribute Y in the output replaces attribute X in the input.

Here's an example in Scrall:

    t #= Floor[Name >> Floor]

The `Floor` Class from our elevator example has the attributes `Name` and `Height` and is populated by some number of `Floor` instances, let's say. The statement specifies that we produce a [[Table Flow]] `t` with the Table Attributes `Name` and `Height` where `Floor` values become `Name` values.

The *rename action* takes a Non Scalar Flow as input and outputs a Table Flow.

### Identifiers
1. ID + Activity + Domain

### Attributes

No non-referential attributes