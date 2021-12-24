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