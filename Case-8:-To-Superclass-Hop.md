[[images/mint-sm-meta-action-tn-2-image-90.png]]

Hopping a generalization relationship from subclass to superclass requires only the relationship name.

    Aset ..= Cset/R1/R2

For clarity, there is  no harm in adding the destination superclass name, but this can be determined just by knowing that it is a Superclass Hop.

    Aset ..= Cset/R1/R2/A

Note that it makes no sense anyway to hop across R2 from B to C. In a Shlaer-Mellor generalization subclass instance sets are always disjoint and you would threfore return the empty set. So assuming that the modeler wants to hop from a subclass to the superclass on a generalization is a safe bet.