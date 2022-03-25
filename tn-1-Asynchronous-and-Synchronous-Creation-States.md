_mint.sm-meta.state.tn.1 / Leon Starr / Version 0.1.0 / 22-3-26 in progress_

Shlaer-Mellor specifies two ways to create an instance, asynchronously and synchronously.

#### Asynchronous Creation

We use this method when the source of the a creation signal does not need to have an instance created immediately. It may synch up with that instance at a future point in time.

A signal is issued with enough information to create the target instance with all attributes, including referential attributes, with initial values. The signal may also specify the initial state.

The MX domain then ensures that the instance is created and triggers a transition into the initial state with any parameters supplied by the creation signal.

[[images/state-subsystem/tn1/asynch-10.png]]


#### Synchronous Creation

[[images/state-subsystem/tn1/synch-10.png]]
