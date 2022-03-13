A Reference is a collection of referential Attributes defined in some source Class that collectively refer to an Identifier in some target Class. The number of Attributes in the Reference always matches the number of Identifier Attributes in the target class's Identifier. It's a one-one mapping. Depending on how the Relationship is formalized (Generalization, simple or associative Association) the number of required References varies.

Here is an example of a simple Association formalization using a Simple Association Reference:

[[images/formalization-subsystem/reference-10.png]]

A Generalization requires a separate Reference for each of its Subclasses whereas an Association formalized by an Association Class one for each Perspective originating from the Association Class. Note that a symmetric reflexive Association has only one Perspective while an asymmetric Association always has two.

### Identifiers
1. Ref + From class + Rnum + Domain

### Attributes
#### Ref

Each type of Reference has its own name. They are `G` for generalization, `S` for simple and `T` and `P` for the association class reference types.

A `G` Reference will originate in a subclass and refer to a superclass.

An `R` Reference will originate in a participating class in an Association not formalized by an Association Class, referring to the Class at the opposing Perspective.

A `T` and `P` Reference will originate in an Association Class. Each Reference will refer along a distinct Perspective, thus,`T` will refer to the `T` Perspective and `P` will refer to the `P` Perspective. With a symmetric reflexive Association, however is only one Perspective, `T`. In that case, both the `T` and `P` references are aligned on this single Perspective.

**Type:** Reference Type `[ G | R | T | P ]`