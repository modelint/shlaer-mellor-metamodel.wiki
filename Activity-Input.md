_An event parameter is a data item passed along with an event._ [\[MB\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources#mb-executable-uml-a-foundation-for-model-driven-architecture-stephen-mellor-mark-balcer-addison-wesley-2002)

An Event Specification must provide a set of data inputs that correspond exactly to the required inputs specified by a State's Activity.

To ensure this correspondence, it is not helpful to think of Event Specifications each defining their own collection of data items and then at some later point chel

Here it is important to separate out the concept of a Signal specify

The data items passed along with 

The Activity in a State specifies a set, which may be empty, of required data inputs. These are often referred to as event parameters. Each of these inputs is a variable and a value


A parameter is a variable (name + type) that specifies a required value.  A state model parameter is a parameter defined within the context of a State Model.  In this context, it specifies data required by a State which must be delivered by any Event triggering a transition into the State.