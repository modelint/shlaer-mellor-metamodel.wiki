Iteration is rarely used in Shlaer-Mellor Activities. Normally, if we have a set of instance references or tuples in a table, we can just feed them into one or more Actions which will operate on all of them. For example, if we want to send a signal to multiple instances, we just flow a set of instance references to a Signal Action.

But sometimes it may be necessary to operate on the input elements in a specific order. This could be the case if data is being written to a log in a particular order, for example.




### Identifiers
1. Action + Activity + Domain

### Attributes

No non-referential attributes