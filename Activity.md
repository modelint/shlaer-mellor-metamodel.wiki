In Shlaer-Mellor Executable UML, computation including data access, signaling, external domain interactions, and other computing is specified in _activities_.

An Activity is best conceptualized as a data flow diagram. Data flows into an Activity either via input [[Parameter]]s specified in a [[Signature]] or by reading [[Attribute]] values in a populated class model. Various processing [[Action]]s are interconnected by [[Flow]]s such that an [[Action]] may execute as soon as all of its input Flows are enabled.


An _activity_ is a set of Actions and Flows, which define some sort of computation. An Activity may be associated with a
State, Method.

The Shlaer-Mellor method has in the past used the term _procedure_, but _activity_ is consistent with UML 
terminology with nothing lost in the translation, so we're sticking with that.

### Identifiers

1. ID + Domain

### Attributes

#### ID
A unique value such as AV1, AV2, etd.

**Type:** Activity ID, based on the Nominal type