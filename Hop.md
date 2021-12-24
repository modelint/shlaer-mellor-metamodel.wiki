Given a set of instance references typed by some Class, a Hop traverses a single Relationship defined on that Class to arrive at the same or a different Class and yields a set of instance references related to the source set across that Relationship.

Thinking of a Relationship as a function mapping one set of instance references to another set of instance references, a Hop simply applies that function to yield its output.

The information required to make an unambiguous traversal depends on the type of Relationship as well as the roles of the source and target Classes in that Relationship.

For example, hopping from a superclass instance in a Generalization Relationship requires both the Relationship name (the Rnum) and the name of the target Subclass. This can be visualized as a data flow diagram:

[[images/hop-10.png]]

Each type of Hop can be described by its own data flow diagram indicating the input necessary to execute an unambiguous traversal.