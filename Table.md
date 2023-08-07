A Table is simply a header consisting of a set of, possibly zero, Table Attribute, Scalar pairs.

So you can think of a Table as an empty table definition, much like a Class. Unlike a Class, a Table is meant to hold intermediate computational results that do not persist outside the scope of an Activity.

In fact, it is a Table Flow (a populated table) that is scoped entirely within an Activity. A Table definition, however, may be associated with a parameter definition, a method output and in any place a Type can be applied. So while a Table Flow exists in a single Activity, a Table definition (type) may be used in the context of multiple Activities.

### Note about Table naming

