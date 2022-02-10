Here a Signal is directed at an Assigner state machine.

Since an Assigner state machine is defined on and manages an Association, the destination will always be an Association's relationship name (Rnum).

And for a single assigner (single instance of a state machine on the Association), the relationship name (and domain name) is sufficient. 

If you have a Multiple Assigner as a destination, you also need to specify a Single Instance Flow to obtain a partitioning instance since there is one state machine instance per partitioning instance.

### Identifier

1. Action + Activity + Domain

### Attributes

No non-referential attributes
