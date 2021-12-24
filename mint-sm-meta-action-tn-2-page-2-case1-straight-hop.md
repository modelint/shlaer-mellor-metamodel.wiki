### Case 1: Straight Hop

Each hop in the path is specified by the relationship name (rnum)

[[images/mint-sm-meta-action-tn-2-image-20.png]]

A straight hop may be performed on any non-reflexive association whether or not it is formalized by an association class.

There are two ways to establish that a hop is a straight hop and not a To Association Class hop.

1. Specify only the association name (if the association class is not specified, it is assumed to be a straight hop)

2. Explicitly specify the destination class, perspective or both

The minimum straight hop specification, however, is simply the relationship name (Rnum)

When navigating to an association (reflexive or non-reflexive) formalized by an association class, there is more than one choice of destination. In this example, a traversal on R2 could lead to either C or D.

Semantically we can disambiguate by indicating that the R2 traversal is a ‘To Association Class Hop’. Since an association can never be formalized by more than one association class, this hop classification suffices.

In your action language you can express this semantic with two choices:

1. Use notation to indicate the type of hop, for example:

    `Aset/R1|-R2`

2. Just specify the destination class (Scrall does this)

    `Aset/R1/R2/D`