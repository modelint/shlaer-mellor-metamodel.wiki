An _ordinal sequence_ is established by an Ordinal Relationship. If the input flow is a Multiple Instance Flow and there is an Ordinal Relationship defined on the Class providing instance references in that flow, the Ordinal Relationship can be traversed in either direction.

Here's an example where a Multiple Instance Flow provides references to a `Point` class:

    << /OR1/next >> {
        DRIVER.Write( PointID : ID, Value )
    }