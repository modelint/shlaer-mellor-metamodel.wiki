A Reference is a collection of referential Attributes in some source Class that collectively refer to an Identifier in some target Class. The number of Attributes in the Reference is determined by the number of Identifier Attributes in the target class's Identifier. Depending on the type of Relationship (Generalization, simple or Association Class) the number of required References varies

For example, a Generalization requires a separate Reference for each of its Subclasses whereas an Association formalized by an Association Class requires two, one for each traversal direction originating from the Association Class.

### Identifiers
1. Ref + From class + Rnum + Domain

### Attributes
#### Ref

Each type of Reference has its own name. They are `G` for generalization, `S` for simple and `T` and `P` for the association class reference types.

A `G` Reference will originate in a subclass and refer to a superclass.

An `S` Reference will originate in a participating class in an Association not formalized by an Association Class, referring to the Class at the opposing Perspective.

A `T` and `P` Reference will originate in an Association Class. Each Reference will refer along a distinct traversal path from the Association Class. In the case of an asymmetric Association each traversal direction is bound to a specific Perspective, thus, `T` will refer to the `T` Perspective and `P` will refer to the `P` Perspective. With a symmetric reflexive Association, however, there are two traversal directions and only one Perspective, `T`. In that case, both the `T` and `P`

Perspective with the exception of a symmetric reflexive Association. In that case, both the `T` and `P` references will 

**Type:** Reference Type `[ G | S | T | P ]`