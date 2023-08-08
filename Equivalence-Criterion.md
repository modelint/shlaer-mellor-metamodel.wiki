Consider the following Selection Actions:

    shaft aslevs( Stop requested == true )
    traffic signal( status == _red )

In both of the above cases the comparison value is a literal Scalar value. In the first statement, we have a boolean true value and in the second an enumerated value. So rather than comparing against a variable Scalar Flow value, we are comparing against a supplied constant value.

We call this an *equivalence criterion* since the only legal comparisons against a constant value are EQUAL and NOT EQUAL.

No input Scalar Flow is defined as is the case with a Comparison Criterion. Instead we set the Equivalence Criterion.Value attribute to the compared value and note the associated Scalar type.

Constants are forbidden in our metamodel, so the associated Scalar type must be either a boolean or enumeration Scalar.