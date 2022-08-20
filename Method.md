A _method_ is a Synchronous Activity defined on some Class and invocable on individual instances of that Class. 
Methods are not defined as part of the Shlaer-Mellor Method and have been added on for a few reasons.

The main purpose of a Method is to simplify State Activities by consolidating 
common processing that might be invoked from more than one State.

A Method also provides a way to define instance based processing on a Class that doesn't really require a State Model.
If the Class can be thought of as always being in the same state `Exists`, for example, there isn't much point in 
defining that State Model.

In many cases, a Method may best handled by a Derived Attribute instead.

All Methods are instance based.

### Identifiers

1. ID + Domain
2. Name + Class + Domain

### Attributes

#### Name

**Type**: Method Name, based on String