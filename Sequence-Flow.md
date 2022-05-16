An explicit sequence from one Action to one or more other Actions in the same Activity is defined with a _sequence flow_.

On a data flow diagram it can be seen as a dashed arrow output from an upstream Action leading to one or more downstream Actions.

### Identifiers
1. Flow + Activity + Domain
2. Name + Source action + Activity + Domain

### Attributes

#### Name

Sequence flows should be used sparingly so there probably isn't much need to make the names that descriptive. A simple number can suffice.
In Scrall it is common to just use `<1>` for example where the actual name is just `1`. But a more descriptive name such as 'shipping completed' may be more helpful, especially if there is more than one Sequence Flow in the same Activity.

**Type:** Flow Name, based on Name