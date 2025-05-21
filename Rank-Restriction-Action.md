Sometimes you need to select the tuple or instance with the greatest or least value of some Attribute.

For example, here is a Scrall statement that selects one instance of Aircraft at the lowest Altitude:

    lowest flyer .= Aircraft(^-Altitude)

The Scrall `^+` symbol indicates that we want a single highest value of Altitude. If we wanted all Aircraft at the same greatest Altitude, we might have written:

    lowest flyers ..= Aircraft(^^-Altitude)

(If you are familiar with the Scrall syntax it may seem that the `..=` select many assigner is redundant, but more than one ranked comparison may appear in the same select statement, so we still specify the distinct cardinalities, one for the overall selection and one per ordered attribute selection).

Without our convenience action, we would need to break this statement down into the following data flow diagram:

[[images/relational-action-subsystem/rank-restrict-action-10.png]]

The first select uses a [[Class Accessor]] to flow all of the Aircraft instances into the RANK action which performs an implicit EXTEND adding a Table Attribute named `_rank` where all Aircraft tuples are ranked by increasing (ascending) Altitude. The resulting relation is fed into a RESTRICT action which grabs the _rank value 1 (there can be only one even if there are multiple Aircraft at the same lowest altitude since _rank is a key).

This single tuple flows into a PROJECT ([[Project Action]]) which passes all Attributes through except for `_rank`. This output is then assigned to lowest flyers after being cast back to an instance flow as directed by the `..=` assignment operator.

Since accessing the greatest or least value(s) of an Attribute or Method output is a common operation, we abstract a convenient composite [[Relational Action]].

It's data flow diagram looks like this:

[[images/relational-action-subsystem/rank-restrict-action-20.png]]

Here the RANK, RESTRICT, and PROJECT are condensed into the single RANK RESTRICT Relational Action. This is particularly helpful since the whole `_rank` addition, manipulation, and removal is now transparent so that the modeler can focus on the real goal which is simply to choose the greatest or least value or values.

To get our second statement,

    lowest flyers ..= Aircraft(^^-Altitude)

where we want potentially multiple instances, we just change the cardinality input to RANK RESTRICT from ONE to ALL. For now at least, the intermediate values (like the top or bottom two) are not supported.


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