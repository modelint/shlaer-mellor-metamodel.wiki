The metamodel provides predefined Actions that execute operations fundamental to the Shlaer-Mellor modeling language such as Select, Signal, Traverse and so forth.  But there are many computations that involve the execution of math and other type specific operations on input data. The mechanics of such operations is outside the scope of Shlaer-Mellor.

The Computation Action gathers any number of Data Flow inputs participating in an expression that applies such non-model defined operations. The position of each input within a parsed expression is provided as a string.

During execution, the data flow values, along with the computational expression can be passed on to type specific operators for evaluation. We assume, then, that a type system along with mechanisms for executing type specific operators will be available to the model execution environment.


### Identifiers
1. ID + Activity + Domain

### Attributes

#### Expression

Let's say that we have three input flows evaluated with boolean logic. Such an expression might be represented like this:

    <F3> and (not <F4> or <F8> or <F3>)

Each input data flow is rerpesented with its Flow ID value enclosed in the parsed expression with all parentheses and operation names retained.

**Type:** Computation -> String