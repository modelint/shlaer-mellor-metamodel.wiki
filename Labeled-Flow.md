Labeled Flows are analagous to temporary variables in a programming language.

Just like a variable, a Labeled Flow associates an input parameter or the output of some Action with a descriptive name.

In Scrall, for example we might see:

    cabin in shaft .= /R2/Cabin

Here the output of a relationship traversal is labeled on the left hand side of an assignment.

Not all Flows need to be labeled. We'll often see a series of Actions propagating data on unlabeled flows since
ew only care about the final result.

### Identifiers
1. ID + Activity + Domain

### Attributes
#### Name
The user


A descriptive name. Flow names need not be unique. This is helpful when a flow is modified by adding or removing instances or tuples by some Action.  See [[Restriction Condition]] for an example.

All flow label names within an Activity must be unique. As with any Flow, the same Labeled Flow may be the source for many destinations, so, when drawn as a data flow diagram, you may see the same name flowing out on multiple arrows emanating from the same source. But this is still a single flow with a single label.

**Type:** Flow Name, based on String
