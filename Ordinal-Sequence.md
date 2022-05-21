An _ordinal sequence_ is established by an Ordinal Relationship. If the input flow is a Multiple Instance Flow and there is an Ordinal Relationship defined on the Class providing instance references in that flow, the Ordinal Relationship can be traversed in either direction.

Here's an example where a Multiple Instance Flow provides references to a `Point` class with the Ordinal Relationship `OR1` defined on it:

    << /OR1/next >> {
        DRIVER.Write( PointID : ID, Value )
    }

Iteration starts with the first instance and proceeds in the `next` direction on that relationship.

### Identifiers
1. Iteration action + Activity + Domain

### Attributes

#### Ascending

An Ordinal Relationship has an ascending and descending perspective each with its own phrase name. Either the ascending or descending perspective.

**Type:** Boolean
