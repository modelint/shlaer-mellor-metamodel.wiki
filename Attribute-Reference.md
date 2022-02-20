“A referential attribute identifies an Attribute whose value is the value of an identifying Attribute in one or more associated Classes.” [\[MB\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources)

[[images/class-attribute-subsystem/attribute-reference-10.png]]

An Attribute Reference is nothing more than a relational constraint restricting the value of some Attribute (for a given instance) to match a corresponding value of a referenced instance's Identifier Attribute. This concept should not be confused with the programming notion of a pointer or handle.

Essentially what we are saying by creating an Attribute Reference is: _This attribute X fully or partially formalizes some relationship Rn by holding a value found in Identifier Attribute Y.  Attributes X and Y may or may not be in the same Class depending on Relationship Rn_.

### Identifiers
1. From attribute + From class + To identifier + To attribute + To class + Domain

### Attributes
(no non-referential attributes)