Relationship navigation refers to the specification of a traversal path on the class model of some subject matter domain.

Here we have three classes {A, B, C} and two associations {R1, R2}:

[[images/mint-sm-meta-action-tn-2-image-10.png]]

Multiplicity, conditionality and attributes are omitted since they are not immediately relevant for our purposes of traversal specification.

We start with an instance set typed by class A. In other words we have a set of instance references to a subset, not necessarily a proper subset, of class A’s instance population.  We can think of these existing an instance flow originating from A. In a textual action language this will most  likely be represented as a variable of type ‘Class A instance reference’.

In Scrall we could initialize this variable as follows:

    Aset ..= A(*) // Get all instances of A

To avoid referring to any attributes, we just go ahead and select all of the instances currently in A’s population as our selection criteria doesn’t matter for this particular study.

Now we would like to initialize another instance variable with the set of instances references typed by the B class related to all of the instances (if any) referenced in our Aset variable obtained by traversing R1. We can do this in Scrall like so:

    Bset ..= Aset/R1  // Assign instance references across R1

We can see that there is no ambiguity in the expression since traversal from A across R1 has class B as its only possible destination.