The metamodel provides predefined Actions that execute operations fundamental to the Shlaer-Mellor modeling language such as Select, Signal, Traverse and so forth.  But there are many computations that involve the execution of math and other type specific operations on input data. The mechanics of such operations is outside the scope of Shlaer-Mellor.

The Computation Action gathers any number of Data Flow inputs participating in an expression that applies such non-model defined operations. The position of each input within a parsed expression is provided as a string.

During execution, the data flow values, along with the computational expression can be passed on to type specific operators for evaluation. We assume, then, that a type system along with mechanisms for executing type specific operators will be available to the model execution environment.


### Identifiers
1. ID + Activity + Domain

### Attributes

#### Expression

**Type:** Computation -> String