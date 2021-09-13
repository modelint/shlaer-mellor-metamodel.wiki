“A class is an abstraction from a set of conceptual entities in a domain so that all the conceptual entities in the set have the same characteristics, and they are all subject to and behave according to the same rules and policies.” [MB](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources)

A Class is represented symbolically on a miUML class diagram as a rectangle with separate rectangular compartments for a name, attributes and other model properties. *Ceci n’est pas une class.*  This symbol is only a visual representation of a Class, and is not the Class itself.  Clearly, a Class may be represented many other ways, such as textually.

[[images/class-10.png]]

### Identifiers

1. Domain + Name
2. Domain + Element (Elements are all numbered uniquely within a Domain)

### Attributes
#### Name
This is the name that appears inside the top compartment of a class rectangle on a class diagram.  Naturally, the name may appear many other places.  It should be descriptive relative to the domain subject matter.

Type: Name

#### Alias
A typically shorter name useful for referring to instances of a Class in a simulation, naming Events on a state chart and any other situation where an abbreviated label is desirable.  For example:

`AIR13: Request clearance( N31809Q )`

An alias is optional since some developers may wish to just use full class names universally, or most of the time, and not bother with devising a set of aliases.  Here the full name is used instead:

`Aircraft13: Request clearance( N31809Q )`

Consequently, this attribute cannot take part in a uniqueness constraint since many Alias values may be blank (and, hence, duplicate) in any given metamodel population.  This also means that where Aliases are employed, there is the possibility 
of seeing duplicate labels: X3 defining an Event on a Class named Flot and X3 also referring to an Event on another Class named “Fragmetizer”.  (A lazy modeler may have used X as an Alias default).  Consider Aliases as purely ornamental.  The uniqueness of the two aforementioned Events would be established using fully qualified Class names such as `Flot.X3`.

Type: Short Name
