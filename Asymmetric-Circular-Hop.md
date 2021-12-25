There are two directions of traversal when hopping an Asymmetric Reflexive Association.

[[images/asymmetric-circular-hop-10.png]]

Given an instance of Waypoint we can look for the previous visit or the next visit. In addition to the relationship number a perspective must be specified.

With any Circular Hop (Symmetric, Asymmetric or Ordinal) there is the possibility of repeatedly hopping until one or more instances are found that meet some condition.

For example, you might want to keep hopping through connected Waypoints to find the one that is furthest rather than the one that is nearest.

    `furthest waypoint .= current waypoint/R1/is visited after~|`

Or perhaps all Waypoints up ahead:

    `upcoming waypoints ..= current waypoint/R1/is visited after/`

The above examples are illustrated with Scrall syntax, but the semantic is that a circular hop additionally specifies `[ first | last | all ]`



### Identifiers
1. **Number** + **Path** + **Domain**

### Attributes

No non-referential attributes