_mint.sm-meta.action.tn.2 / Leon Starr / Version 1.0.0_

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

    `Aset/R1/R2/D`[[images/mint-sm-meta-action-tn-2-image-30.png]]

### Case 2: To Association Class Hop

In Scrall, you need to specify the destination association class name.

When navigating to an association (reflexive or non-reflexive) formalized by an association class, there is more than one choice of destination. In this example, a traversal on R2 could lead to either C or D.

Semantically we can disambiguate by indicating that the R2 traversal is a ‘To Association Class Hop’. Since an association can never be formalized by more than one association class, this hop classification suffices.

In your action language you can express this semantic with two choices:

1. Use notation to indicate the type of hop, for example:
    `Aset/R1|-R2`
2. Just specify the destination class (Scrall does this):
    `Aset/R1/R2/D`[[images/mint-sm-meta-action-tn-2-image-40.png]]

### Case 3: From Asymmetric Association Class Hop

When navigating from an asymmetric (two distinct perspective) association formalized by an association class, there is more than one choice of destination starting from the association class and working outward.

Starting from the association class it is necessary to specify either the destination class or perspective (verb phrase).

### Case 4: From Symmetric Association Class Hop

[[images/mint-sm-meta-action-tn-2-image-50.png]]

A symmetric association features only one perspective. In the Territory adjacency example we say that a Territory is adjacent to another Territory. Saying that Brazil is adjacent to Venezuela is the same as saying that Venezuela is adjacent to Brazil.

When an association class formalizes a symmetric reflexive association, there is only one way to hop from the association class and it is not necessary to specify a destination class or perspective.

### Case 5: Symmetric Hop

[[images/mint-sm-meta-action-tn-2-image-60.png]]

A symmetric hop is similar to a straight hop except that the traversal leads back to the originating class. If only the relationship number is specified, this is assumed and no further information needs to be specified.

### Case 6: Asymmetric Circular Hop

[[images/mint-sm-meta-action-tn-2-image-70.png]]

There are two directions of traversal when hopping an asymmetric reflexive association. Given an instance of Waypoint we can look for the previous visit or the next visit. In addition to the relationship number a perspective must be specified.

With any Circular Hop (Symmetric, Asymmetric or Ordinal) there is the possibility of repeatedly hopping until one or more instances are found that meet some condition.

For example, you might want to keep hopping through connected Waypoints to find the one that is furthest rather than the one that is nearest.

    furthest waypoint .= current waypoint/R1/is visited after/~|

Or perhaps all Waypoints up ahead:

    upcoming waypoints ..= current waypoint/R1/is visited after/~*

The above examples are illustrated with Scrall syntax, but the semantic is that a circular hop additionally specifies [ first | last | all ]

### Case 7: Ordinal Hop

[[images/mint-sm-meta-action-tn-2-image-80.png]]

An ordinal hop is just like an Asymmetric hop since it also has two perspectives.

OR1 is formalized by the Height and Tower stack attributes. Increasing values of Height are unique within a Tower Stack (separate vertical unit of a Building)

Instead of using referential attributes, an ordinal relationship uses a relational operation that selects all floors higher than a given floor and then chooses the lowest value in that subset effectively gives us the next highest floor.

Traversal in one direction or the other requires the relationship name and either the next ascending or descending value as indicated by the perspective name.

    next highest floor .= my floor/OR1/higher

### Case 8: To Superclass Hop

[[images/mint-sm-meta-action-tn-2-image-90.png]]

Hopping a generalization relationship from subclass to superclass requires only the relationship name.

    Aset ..= Cset/R1/R2

For clarity, there is  no harm in adding the destination superclass name, but this can be determined just by knowing that it is a Superclass Hop.

    Aset ..= Cset/R1/R2/A

Note that it makes no sense anyway to hop across R2 from B to C. In a Shlaer-Mellor generalization subclass instance sets are always disjoint and you would threfore return the empty set. So assuming that the modeler wants to hop from a subclass to the superclass on a generalization is a safe bet.

### Case 9: To Subclass Hop

[[images/mint-sm-meta-action-tn-2-image-100.png]]

There is potential ambiguity when hopping from a superclass. It is therefore necessary to specify the subclass name.

    Cset ..= Aset/R2/B/R1

### Summary

Now we are in a position to model the key entities necessary to specify traversal across the class model.

We do not specify any filtering of instances or selections beyond simple navigation. Selection and filtering is a distinct problem that can be combined with navigation.

A Path defines a sequence of Hops along contiguous Relationships on a Class Model.

A single Hop leads from an Instance Flow typed by some source Class across a single Relationship and yields another Instance Flow typed by some destination Class.

Each different kind of Hop defines the minimum information necessary to specify an unambiguous traversal.

First we distinguish between Association and Generalization Hops.

Among Association Hops we have Straight, Association and Circular Hops.

Circular Hops apply to Associations with all Perspectives on the same Class.

It is possible to specify that a Circular Hop be repeated to grab the results of the first Hop, last Hop or all Hops. Repeated Hops terminate when the empty set is obtained or only previously selected hops have been encountered. This prevents non-terminating traversal cycles.

An Association Class Hop can be a To Association Class, From Symmetric or From Asymmetric Association Class Hop.

Hopping toward an Association Class requires specifying only the type of Hop and the relationship name.

In addition to the relationship name, a perspective must be supplied on a Circular Hop that is  Asymmetric or Ordinal. You also need to supply the perspective when performing an Asymmetric Association Class Hop.

And on a Straight Hop (from one class to another with or without an Association Class present) requires only specification of the relationship name.


##### [Hop Specification Reference](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Hop-Specification-Reference)

##### [Hop Actions](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Hop-Actions)