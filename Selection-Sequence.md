A _selection sequence_ may be defined by specifying ascending or descending order for one or more Attributes of a Class. Each such Attribute must have a type that supports greater than/less than comparison operations.

We can order a set of Aircraft instances as follows:

    << Aircraft( +^Altitude, -^Airspeed ) >> {
        LOG.LogData( Item1: Altitude, Item2: Airspeed )
    }

All instances of Aircraft in the Iteration Instance Input flow are ordered by ascending Altitude and descending Airspeed.

### Identifiers
1. Iteration action + Activity + Domain

### Attributes

No non-referential attributes