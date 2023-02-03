Welcome to the Shlaer-Mellor metamodel wiki!

The complete metamodel is beginning to take shape. Most of the loose ends are in the Action Metamodel subsystems at this point.

As of 22-11-20 I have written Python code in the [class-model-dsl repository](https://github.com/modelint/class-model-dsl) to generate a database schema from the metamodel and then populate it with user models. I am using the [Elevator Management models](https://github.com/modelint/elevator) as initial test input. The .xmm files used in this repository to define the class models has been upgraded to the .xcm format (Executable Class Model). This format captures the relationship formalizations, so they are being removed from the wiki descriptions as I go along.

So far the domain, class, state and event subsystems (minus polymorphic events for now) have loaded along with the complete elevator class model and the cabin and transfer state models. As of 23-2-2, I have started on the action semantic subsystems, starting with the Activity subsystem. I am updating the metamodel here as I go along since faults are exposed in the process populating the database (which is why I'm doing that now!) 

This involves declaring a complete rough draft of the metamodel ready subject to more rigorous testing. This will involve a lot of activity specifying a DSL (extending the existing .xmm and .xsm formats currently used to draw class and state models with Flatland.

It will also be necessary to specify a database schema that can be populated from these files.

Developing out the parsers (in python) and the database (sql-lite) should help shake out lots of issues.

This is still a work in progress, but I am doing my best to get to the point where we are in a release cycle so that we can get anyone interested in helping productively involved.

A significant milestone will be populating the Elevator Case Study into the metamodel and then generating code for a target MX (Model Execution) environment.

– Leon