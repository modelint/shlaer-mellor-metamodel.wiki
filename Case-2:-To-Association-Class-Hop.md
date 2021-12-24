[[images/mint-sm-meta-action-tn-2-image-30.png]]

In Scrall, you need to specify the destination association class name.

When navigating to an association (reflexive or non-reflexive) formalized by an association class, there is more than one choice of destination. In this example, a traversal on R2 could lead to either C or D.

Semantically we can disambiguate by indicating that the R2 traversal is a ‘To Association Class Hop’. Since an association can never be formalized by more than one association class, this hop classification suffices.

In your action language you can express this semantic with two choices:

1. Use notation to indicate the type of hop, for example:
    `Aset/R1|-R2`
2. Just specify the destination class (Scrall does this):
    `Aset/R1/R2/D`