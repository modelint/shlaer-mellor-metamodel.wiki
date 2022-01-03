_mint.sm-meta.action.tn.5 / Leon Starr / Version 0.1.0_

In the [tn.4](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Linking-Actions-Tech-Note) we saw how a creation action can be combined with a single get reference primitive to create a new instance with a reference to some other instance.

But what do we do with a class holding references across multiple relationships?

Let's consider an example:

[[images/mint-sm-meta-action-tn-5-image-10.png]]

The Scrall might look like this:

    mlc .= *Multi Lane Change( Turn direction: dir ) &R6 v, dest lane
    mlc &R8 spec
    mlc &R7 start lane, *Single Lane Change( Target lane open: false, Max time exceeded: false ) 



