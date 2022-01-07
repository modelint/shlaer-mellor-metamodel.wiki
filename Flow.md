A Flow is a data or control dependency on or between Actions in a single Activity. An Action may execute only when each of its input Flows is active. In the case of a Data Flow, this means that data is available. In the case of a Control Flow, some condition has been met, but no data is transferred.

Any data entering an Activity or exchanged between Actions is represented as a Flow. It’s easiest to just imagine arrows entering or connecting processes within an Activity’s data flow diagram.

Keep in mind, though, that this action metamodel does not model any particular visualization syntax, written or drawn. There are several cases, for example, where a drawn arrow on a data flow diagram does not correspond to an instance of Flow in the metamodel.

### Identifiers
1. ID + Activity + Domain

#### ID
A unique value

**Type:** Selection ID, based on the Nominal type