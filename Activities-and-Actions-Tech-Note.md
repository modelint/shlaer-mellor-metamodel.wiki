_mint.sm-meta.action.tn.1 / Leon Starr / Version 0.1.0_

Here we will take inventory of the different types of Activities as well as primitive and composite actions that must be formalized as part of the Action Metamodel.

### Activities

An Activity is a set of zero or more Actions and Flows. There are five defined as part of Shlaer-Mellor:

* State Activity
* Class Method
* Domain Operation
* External Entity Operation
* Attribute Derivation

These are the only placed within a modeled domain where action language is used. An argument can be made that the Domain Operation activity is unnecessary, but it is defined as part of the original standard so we'll leave it in the metamodel for now.

### Actions

#### Reading attributes

We can read the values of multiple attributes using the **Read attributes** primitive action.

[[images/mint-sm-meta-action-tn-1-image-10.png]]

This primitive action can read multiple attribute values of a single instance. Since instance data is populated as a class table, it makes sense that you would output a table value.

In Scrall we could assign the output to a table value flow:

    atcinfo #= some atc.(Name, Rating)

The table variable/flow `atcinfo` is a single row table with the headers `Name:Name` and `Rating:Experience Level`

Most of the time what you really want is a scalar value (no table heading, just a single value). This can be achieved by adding a primitive that extracts one or more attributes of a single row table.

[[images/mint-sm-meta-action-tn-1-image-20.png]]

Here the Scrall would be:

    atc name = some atc.Name

We can extract multiple scalar values if we like:

[[images/mint-sm-meta-action-tn-1-image-30.png]]

And write in Scrall:

    atc name, atc rating = some atc.(Name, Rating)

Since we often work with scalars we can condense these two primitives into a single composite action like so:

[[images/mint-sm-meta-action-tn-1-image-40.png]]

#### Writing (updating) attributes

We can use the update primitive introduced in tn4 to update any set of attributes belonging to the same class.

[[images/mint-sm-meta-action-tn-1-image-50.png]]

The Scrall for this action could be:

    atc update table #= Rating: in.new rating, Eyesight correction: in.latest eyesight status
    atc to update.(Rating, Eyesight correction) = atc update table

The above could have been written in one line without the need for an table variable, but it still looks a bit heavy handed. Unless we want that variable for some kind of table operation, which we don't in this case, it is easier to just apply the scalar values directly. We can use a sequence to apply each value to the correct class model attribute.

We can use a primitive to generate the table and then feed it into the update primitive. Going a step further, as we did with the update action, we can create a composite action that hides the table step as shown:

[[images/mint-sm-meta-action-tn-1-image-60.png]]

Then we can simplify the Scrall to be:

    atc to update.(Rating, Eyesight correction) = in.new rating, in.latest eyesight status


