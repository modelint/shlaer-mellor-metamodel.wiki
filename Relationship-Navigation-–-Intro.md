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

In fact, we can go a step further to get all related C instances via both R1 and R1 like so:

    Cset ..= Aset/R1/R2

Again, there is no ambiguity in this specification. If you hop across R1 from a set of A instance references to a set of B instance references and from there across R2 you must land on the C class and hence a set of C instance references.  Note that if any hop yields an empty set, all subsequent hops will yield empty sets.

We can refer to each traversal across an association as a _hop_.

We can define a _path_ as a sequence of hops from an originating instance set.

Each action language may use a different syntax for specifying the semantics of path and hop. For consistency, we will use Scrall for this exploration, but our focus will always be on identifying the semantics that can be supported by any action language syntax.

The question we wish to explore in this technical note is:

_What is the minimum amount of information necessary to specify an unambiguous path across a sequence of relationships on a class model?_

For association relationships that are not formalized by association classes where each association connects two distinct classes, i.e non-reflexive associations, we can see that a sequence of relationship names, R1, R2, etc. following an initial instance set suffices.

But what minimal set of information must we supply when we traverse a mix of generalization relationships, association classes, reflexive relationships and so forth?  Let’s find out!
