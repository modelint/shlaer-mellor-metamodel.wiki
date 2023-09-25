Within an Activity, a Sequence Flow establishes a control dependency between a single upstream Action and a downstream Action (if we think of control as a stream). So the downstream Action may execute only after the upstream Action has completed processing.

Ordinarily we might use a Data Flow to establish such a dependency, but sometimes the upstream Action is manipulating stored data (Class Attribute values) that will be processed by the downstream Action.

What do we dow when multiple

A downstream Action may need to wait until multiple upstream Actions in the same Activity complete before proceeding. Assuming there is no data flow dependency between the upstream Actions and the downstream Action, a Sequence Flow from each upstream Activity must be enabled to signal to the dow

### Identifiers
1. Output flow + Activity + Domain

### Attributes

No non-referential attributes.