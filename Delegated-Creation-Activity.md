Consider the following example from the Elevator Case Study where the `R53` Assigner issues an `Execute` [[Event]] to the `Transfer` [[Class]].

The Scrall statement indicates that a new instance of `Transfer` will be created, with all attributes initialized to appropriate values, when the signal is received and a transition from an [[Initial Pseudo State]] will be triggered by the `Execute` event.

A _delegated creation activity_ is a generated Activity that initializes the attributes of the new instance. Since the process of initializing referential and non-referential attributes is systematic, and must be done correctly and consistently, we do not let the user define this kind of Activity directtly.

Instead, we take the initialization flows supplied and linking cues provided by the initiating Action along with the populated metamodel information about the target Class and its required relationships to generate a hidden (internally managed) Delegated Creation Activity that you can think of as being associated with the Initial Pseudo State. 

