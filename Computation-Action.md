The metamodel provides predefined Actions that execute operations fundamental to the Shlaer-Mellor modeling language such as Select, Signal, Traverse and so forth.  But there are many computations that involve the execution of math and other type specific operations on input data. Consider the following expression:

y = b.power(3) + c - d * e.abs

We assume that our target programming language, be it in the compiled output of a model or in a runtime model interpreter is perfectly capable of evaluating mathematical expressions. The role of our data flow diagram is simply to gather the inputs together (b, c, d and e) and flow them, along with there enclosing math expression so that they are available for execution.

Assuming the standard math operators like +, -, *, / will be available this data flow diagram packages up the rest into a computation like so:

[[images/computation-subsystem/computation-10.png]]





The mechanics of such operations is outside the scope of Shlaer-Mellor.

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