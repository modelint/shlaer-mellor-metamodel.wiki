_mint.sm-meta.action.tn.7 / Leon Starr / Version 0.1.0 / 22-2-7_

A signal can be generated inside an Activity in one of three forms based on destination (or lack thereof):

A Signal can:

1. Be addressed to a specific Instance and trigger an Event in its Lifecycle State Machine.
2. Be addressed to an Association and trigger an Event on its Assigner State Machine.
3. Be designated as a creation signal in which case it is used to create some Instance asynchronously.

Each of these three kinds of Signal may be dispatched immediately, at some designated time, or after a designated delay.

Each generated Signal has an associated Signal Specification providing a signature requiring a set of Signal Parameters.
Each Signal Parameter is typed as some Scalar, Instance Reference, Table, or Tuple.
