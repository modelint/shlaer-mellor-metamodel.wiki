_mint.sm-meta.action.tn.9 / Leon Starr / Version 0.1.0 / 22-4-10_

To select subset of instances from a class we apply the instance filter action.

Inputs to this action are a single Class and a filter expression. The output is an instance flow.

Let's consider an example taken from the Scrall documentation.

    high and fast aircraft ..= Aircraft( Altitude > high alt and Airspeed > min fast speed )

The data flow diagram for this statement looks like this:

[[images/action/tn9-10.png]]

The filter expression is composed by a separate predicate expression domain. Metamodeling has little to do with this subject matter so we don't attempt to incorporate predicate building into our metamodeling domain. We are responsible for identifying the expression inputs and configuring the necessary comparison operators.

The filter expression is built using an external domain represented by the gray box in the figure above.