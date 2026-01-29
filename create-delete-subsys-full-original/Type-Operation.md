An operator that takes a single Scalar input and yields a single Scalar output is defined as a _type operation_. The term 'operator' as defined by Date and Darwen provides much more capability (update with no return value, for example). Ultimately, we want to extend the metamodel to accommodate all such operator capabilities.

Note, that we do have a hack for the update operator.

[[images/type-subsystem/type-operation-10.png]]

In the above Scrall statement we traverse from the executing instance to an instance of `Top Bank Level`. We then invoke the `unset` Type Operation on the value of the `Calling down` Attribute. We parse this into a [[Read Action]], a Type Operation, and a [[Write Action]].

### Identifiers
1. ID + Activity + Domain

### Attributes

#### Name

This is a name of an operator such as `unset`, `to celsius`, etc.

**Type:** Name -> Type Operation Name