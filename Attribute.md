“An attribute is the abstraction of a single characteristic possessed by all the entities that were, themselves, abstracted as a Class.” [Mellor, Balcer](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources).

[[images/attribute-10.png]]

The complete set of Attributes in a Class should be meaningful for all instances of that Class.  This means that each instance of a Class should provide a value for each of its Attributes under all circumstances.  The non-value ‘not applicable’ may never be used.

That said, there is a bit of an exception to this rule in the case of a Referential Attribute that refers to a 0..1 / 1c / one-conditional side of an Association.  In this case, the Referential Attribute may be assigned the special value ‘none’ to indicate that no link is present at the moment.  Note the difference with ‘not applicable’ in that the Referential Attribute is still applicable, but is not linked at the moment.  It is similar in the sense that conditional references yield conditional logic (if the link is there, do this, if not do that) which is nice to avoid when possible for the same reason ‘not applicable’ is bad.

### Identifiers

1. Name + Class + Domain

No two Attributes share the same name within a Class.

### Attributes

#### Name
This is the name that appears inside the class rectangle symbol on a class diagram.  Naturally, it may appear many other places.  It should be descriptive and typically between 1-30 characters.

Type: Name
