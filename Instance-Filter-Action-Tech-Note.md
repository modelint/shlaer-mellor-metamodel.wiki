_mint.sm-meta.action.tn.9 / Leon Starr / Version 0.1.0 / 22-4-10_

To select subset of instances from a class we apply the instance filter action.

Inputs to this action are a single Class and a filter expression.

Let's consider an example taken from the Scrall documentation.

    high and fast aircraft ..= Aircraft( Altitude > high alt and Airspeed > min fast speed )


[[images/action/tn9-10.png]]

The filter expression is built using an external domain represented by the gray box in the figure above.