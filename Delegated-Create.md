When a Class is created asynchronously with respect to the initiating Activity, we say that its creation is delegated.

The initiating Activity may be an Activity in a Lifecycle (Assigners may not create instances) or Method (unless invoked by an Assigner Activity). In fact, we need to insure that an Assigner may not attempt instance creation indirectly by invoking a Method that invokes another Method, etc.)

While an External Entity Ingress Operation has the ability to create instances, it is limited to Local Create actions.

### Identifiers
1. Action + Activity + Domain

### Attributes

No non-referential attributes



