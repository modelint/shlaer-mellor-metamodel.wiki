Sometimes you need to select the tuple or instance with the greatest or least value of some Attribute.

For example, here is a Scrall statement that selects an instance of Aircraft at the lowest Altitude:

    lowest flyer .= Aircraft(1, ^+Altitude)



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