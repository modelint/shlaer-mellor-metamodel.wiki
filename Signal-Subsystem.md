_mint.sm-meta.action.td.1 / Leon Starr / Version 1.0.0_

Here we model the signal action which enables asynchronous interaction among state machines.

While the concept of a signal is defined in the UML notation, Shlaer-Mellor doesn't formally define a signal in its metamodel. It is sufficient to define an [[Event]] and then regard signaling as the process that causes an Event to occur. The UML makes a distinction between time and signaled Events, for example. But Shlaer-Mellor achieves the result by signaling an Event that is possibly delayed.

So in this subsystem, we will often refer to a signal when describing an Action that causes an Event to occur.

Relationship numbering range: R850-R874

#### [Class Diagram](https://github.com/modelint/shlaer-mellor-metamodel/blob/main/action-language-metamodel/signal-action-subsystem/signal-action.pdf)

##### Class descriptions
+ [[Cancel Delayed Signal Action]]
+ [[Delivery Time]]
+ [[Initial Signal Action]]
+ [[Multiple Assigner Partition Instance]]
+ [[Signal Action]]
+ [[Signal Assigner Action]]
+ [[Send Signal Action]]
+ [[Signal Completion Action]]
+ [[Signal Instance Action]]
+ [[Supplied Parameter Value]]


##### Relationship descriptions
+ [[R850]]
+ [[R851]]
+ [[R852]]
+ [[R853]]
+ [[R854]]
+ [[R855]]
+ [[R856]]
+ [[R857]]
+ [[R858]]
+ [[R859]]
+ [[R860]]
+ [[R862]]
