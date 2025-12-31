An operator that takes a single Scalar input and yields a single Scalar output is defined as a _type operation_. The term 'operator' as defined by Date and Darwen provides much more capability (update with no return value, for example). Ultimately, we want to extend the metamodel to accommodate all such operator capabilities.

Note, that we do have a hack for the update operator.

 /R38/Top Bank Level.Calling down.unset

In the above Scrall statement we traverse from the executing instance to an instance of `Top Bank Level`. We then invoke the `unset` Type Operation on the value of the `Calling down` Attribute. We parse this into [[Attribute Read]], Type Operation, and a [[Attribute Write]] actions.

### Identifiers
1. ID + Activity + Domain

### Attributes

#### Name

This is a name of an operator such as `unset`, `to celsius`, etc.

**Type:** Name -> Type Operation Name