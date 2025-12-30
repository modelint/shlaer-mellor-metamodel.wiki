There may be any number of Data Flows in the Activity housing the Initial Signal Action that contain values necessary to initialize the attribute values of the newly created instance. We need a way to make these values available to the Delegated Creation Activity which creates the instance and sets those values.

An _initialization source_ is exactly that: a Data Flow in the Activity where the initial signal is emitted (the source Activity) holding a value required by the Delegated Creation Activity (the target Activity).

[[images/activity-subsystem/initialization_source_10.png]]

See [[R844]] to see how this Data Flow is bound to a Data Flow in the target Activity.

### Identifiers
1. Signal action + Signal activity + Domain + Creation activity + Source flow

### Attributes

No non-referential attributes.