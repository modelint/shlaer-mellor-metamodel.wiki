_mint.sm-meta.state.tn.1 / Leon Starr / Version 0.1.0 / 22-3-26 in progress_

Shlaer-Mellor specifies two ways to create an instance in both OOA96 and Mellor-Balcer, asynchronous and synchronous.

#### Asynchronous Creation

Asynchronous creation is called self creation in OOA96. MB calls it asynchronous creation. I will stick to the MB terminology as it appears to be the most common.

This method involves sending a signal from some [[Activity]] 


We use this method when the source of the creation signal does not need to have an instance created immediately. It may synch up with that instance at a future point in time.

A signal is issued with enough information to create the target instance with all attributes, including referential attributes, with initial values. The signal may also specify the initial state.

The MX domain then ensures that the instance is created and triggers a transition into the initial state with any parameters supplied by the creation signal.

The activity associated with the initial state is executed since there is a transition into the state.

[[images/state-subsystem/tn1/asynch-10.png]]


#### Synchronous Creation

Here a create action is executed which supplies the initial attribute values and may specify the target state.

The instance is created in this state which means that any activity in the target state will not be executed. Note that re-entry into the state after creation would trigger that activity.

[[images/state-subsystem/tn1/synch-10.png]]
