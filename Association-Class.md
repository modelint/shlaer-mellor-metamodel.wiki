An Association Class is a Class that abstracts a set of things each of which is dependent on a mapping between two Instances along some Association.  

A `Dog License`, for example, may crystallize the `owns` Association between the `Person` and `Dog` Classes. Each `Dog License` instance would come into existence as a mapping is established between a `Person` and a `Dog` on the `owns` Association. When a `Dog License` is deleted, the corresponding mapping between `Person` and `Dog` would also be eliminated.

Under no circumstances may a `Dog License` instance exist independently of a Person — owns — Dog instance mapping.

To play the role of Association Class, a Class must be bound to a single Association.

The referential Attributes and one or more Identifiers are composed according to well defined relational rules which take into account the multiplicity on each side of the bound Association.

An Association bound to an Association Class consists of one or two participating classes and one Association Class. In the Dog License example, Dog and Person would play the roles of participating classes and Dog License would be the Association Class. If the Association is reflexive, there will be only one participating class and one Association Class.

As shown below, a Class may not play both the participating class role and the Association Class role on the same Association. Furthermore, a Class may not play the Association Class role on more than one Association. Other than those restrictions, any Specialized or Non-specialized Class may play the role of Association Class on some Association.