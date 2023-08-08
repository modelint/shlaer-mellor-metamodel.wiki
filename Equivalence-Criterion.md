Consider the following Selection Actions:

    shaft aslevs( Stop requested == true )
    traffic signal( status == _red )

In both of the above cases the comparison value is a literal Scalar value. In the first statement, we have a boolean true value and in the second an enumerated value. So rather than comparing against a variable Scalar Flow value, we are comparing against a supplied constant value.

This is only possible with the boolean type and enumerated types. You can argue that the boolean type is just a simple case of enumeration, but our metamodel handles them as distinct types since booleans have always been first class citizens in the copmuting world.