Sometimes you need to select the tuple or instance with the greatest or least value of some Attribute.

For example, here is a Scrall statement that selects one instance of Aircraft at the lowest Altitude:

    lowest flyer .= Aircraft(^+Altitude)

The Scrall `^+` symbol indicates that we want a single highest value of Altitude. If we wanted all Aircraft at the same greatest Altitude, we might have written:

    lowest filyers ..= Aircraft(^^+Altitude)

(If you are familiar with the Scrall syntax it may seem that the ..= select many assigner is redundant, but more than one ranked comparison may appear in the same select statement, so we still specify the distinct cardinalities, one for the overall selection and one per ordered attribute selection).





    destination heights(1, ^-(Height >= current floor height))


This Acttion combines the Rank and Restrict primitive relational operations as a convenience.

They make it possible to select the greatest or least value for a given Model Attribute (class or table).



Each instance or tuple is ordered by the Attribute value and only the highest (ascending) or lowest (descending) tuples are chosen.



In the `destination heights` Table Flow we compare each tuple's `Height` value against all of those of all of the other tuples to obtain all tuples with the minimum (`^-` means rank ascending) `Height` value. The Comparison Criterion then evaluates that subset of Height values greater than or equal to the value of the input Scalar Flow labled as `current floor height`.  The `1` to the left of the expression ensures that at most one tuple will be in the output Table Flow.


### Identifiers
1. ID + Activity + Domain

### Attributes

#### Order


**Type:** Ascending Descending `:: [ ascending | descending ]`

#### Selection cardinality

By default, the `ALL` value is assumed. Thus all instances or tuples matching the Restriction Condition are selected. If no criteria
are provided, all instances are selected.

In some cases it may be desirable to yield a single tuple or instance even if multiple tuples or instances satisfy the Restriction Condition. A combination of Ranking and Comparison Criterion that choose the highest priority `Tasks`, for example, might want to only choose one. If `1` cardinality is specified, at most one tuple or instances will result. Note that zero is always a possibility.

It is also possible to insist on `0` instances or tuples as a result. In effect, the empty set is obtained which has a variety of uses in certain computations. Consider the following:

    ready for takeoff ..= Aircraft(0)

In the above statement a Multiple Instance Flow labeled as `ready for takeoff` flowing the empty set of Aircraft. This may appear to do nothing, but, in fact, we have established the Type of the Instance Flow as `Aircraft`. Later on, we could say:

    ready for takeoff += aircraft in position

Here we have added the instances on the right hand side to the left hand side.

Notice also that the `ready for takeoff` label is now a name that refers to two distinct Instance Flows, the flow from the Selection Action and the flow from the Instance Set Action (ADD).

**Type:** Cardinality, a positive integer greater or equal to zero or `ALL`