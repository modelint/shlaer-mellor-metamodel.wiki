A collection of computational operations that, taken together, yields a single named result ia an *assignment*.

When describing an Activity textually in a language such as Scrall, we typically use local variables to collect intermediate results.

Consider an example assignment in Scrall:

    destination heights #= ((requested stops.(Floor, Shaft) + requested floors) ## Floor[Name >> Floor]).(Floor, Height)

Here we are using the `#=` table assignment operator to place a table value in the `destination heights` variable.

On the right hand side of the assignment there is a nested expression consisting of multiple operands and operators that ultimately yield the assigned value.

The metamodel action semantics must be independent of any action language. To accomplish this, we think in terms of data flow semantics. So what we really see in our example is set of computational operations UNION `+`, JOIN `##` and some relational restriction, projection, and attribute rename `>>` operations.

Not that the outputs of many of these operations are unlabeled. It is only the complete result of the right hand side expression that is assigned a name on the left hand side.