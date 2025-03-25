_mint.sm-meta.xe.td.1 / Leon Starr / Version 0.1.0 / 2025-3-24_

The vast bulk of the Shlaer-Mellor Metamodel subsystems are concerned with specifying modeling language semantics. They define the building blocks and the rules for combining these components to define the logic and dynamics of a user's software system.

Let's say that you are a user defining the Elevator Case Study system, for example. The building blocks of the modeling language give you classes, attributes, relationships of various types, lifecycles, assigners, actions, and so forth. You name and combine these to create a model of the Elevator domain.

To breathe life into that elevator model, you need to populated the classes with instances: shafts, cabins, floors and such. For each instance of a class with a lifecycle defined, you want to put that instance in an initial state. And then you want to trigger events to kick the system into action and watch the instances move through their states executing actions.



Here, in this very small subsystem, we model the dynamic properties of populated running models.

Subsystem range: 2000-2099

#### [Class Diagram](https://github.com/modelint/shlaer-mellor-metamodel/blob/main/execution/execution-subsystem/execution_cd.pdf)

#### State machine diagrams

+ [State Machine](https://github.com/modelint/shlaer-mellor-metamodel/blob/main/execution/execution-subsystem/state_machine.pdf)

##### Class descriptions

+ [[Action Execution]]
+ [[Active Event]]
+ [[Activity Execution]]
+ [[Destination State]]
+ [[Dispatched Event]]
+ [[Instance]]
+ [[Instance State Machine]]
+ [[Method Activity Execution]]
+ [[Multiple Assigner State Machine]]
+ [[Non Self Directed Event]]
+ [[Self Directed Event]]
+ [[State Activity Execution]]
+ [[Single Assigner State Machine]]
+ [[State Machine]]
+ [[Supplied Parameter Value]]


##### Relationship descriptions

+ [[R2001]]
+ [[R2002]]
+ [[R2003]]
+ [[R2004]]
+ [[R2005]]
+ [[R2006]]
+ [[R2007]]
+ [[R2008]]
+ [[R2009]]
+ [[R2010]]
+ [[R2012]]
+ [[R2013]]
+ [[R2014]]
+ [[R2015]]
+ [[R2016]]
+ [[R2017]]
+ [[R2018]]
+ [[R2019]]
