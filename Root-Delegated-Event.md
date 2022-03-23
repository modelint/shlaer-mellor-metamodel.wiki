A Polymorphic Event Specification defines the name and signature of multiple polymorphic Events distributed throughout one or more Generalizations.

The most general of these Events will be defined on the highest level Superclass. This event won't have been delegated to from any other Event.

In the bank account example, the `Open` and `Close` events associated with the Account Superclass are Root Delegated Events. This is because the Account class does not play a Subclass role in any Generalization, but more importantly