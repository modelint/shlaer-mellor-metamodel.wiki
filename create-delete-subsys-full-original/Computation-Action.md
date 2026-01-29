The Computation Action gathers any number of Data Flow inputs participating in an expression that applies such non-model defined operations. The position of each input within a parsed expression is provided as a string.

During execution, the data flow values, along with the computational expression can be passed on to type specific operators for evaluation. We assume, then, that a type system along with mechanisms for executing type specific operators will be available to the model execution environment.

The metamodel provides predefined Actions that execute operations fundamental to the Shlaer-Mellor modeling language such as Select, Signal, Traverse and so forth.  But there are many computations that involve the execution of math and other type specific operations on input data. Consider the following expression:

y = b.power(3) + c - d * e.abs

We assume that our target programming language, be it in the compiled output of a model or in a runtime model interpreter is perfectly capable of evaluating mathematical expressions. The role of our data flow diagram is simply to gather the inputs together (b, c, d and e) and flow them, along with there enclosing math expression so that they are available for execution.

Assuming the standard math operators like +, -, *, / will be available this data flow diagram packages up the rest into a computation like so:

[[images/computation-subsystem/computation-10.png]]

Let's first break down the Scrall statement at the top. Scrall doesn't provide an exponent operator, at present anyway, so the power Type Action is supplied. We want to cube the value of b, so we supply 3 as the argument to the power opertion. But Scrall does not permit literal values so we use a type selector to grab the value 3 from the set of integers. Similarly we provide a Type Action for the absolute operator.

We then package all of the scalar inputs into the Computation Action and supply the complete expression which replaces the variable names with scalar flow ids.

But why did we pass along the simple math operators and manage the power and absolute functions ourselves? Surely the target platfrom can
is likely to provide those functions as well?  Assuming that's the case, we could supply a dictionary mapping commonly available functions like `power` and `abs` and let the target platform fill these in.  If so, we could generate a much simpler data flow diagram like so:

[[images/computation-subsystem/computation-20.png]]

The expression supplied to the Computation Action includes both the input flow ids and the names of the mapped operations.

The execution environment can then execute the math directly, but it has to replace the named operations, abs and power, with the corresponding functions it has available as indicated by that dictionary we built on the side.

We can also see that the value name `3` in the type selector, `int[3]` is replaced by the selected value in the generated expression fed into the Computation Action.



### Identifiers
1. ID + Activity + Domain

### Attributes

#### Expression

Let's say that we have three input flows evaluated with boolean logic. Such an expression might be represented like this:

    <F3> and (not <F4> or <F8> or <F3>)

Each input data flow is rerpesented with its Flow ID value enclosed in the parsed expression with all parentheses and operation names retained.

**Type:** Computation -> String