_mint.sm-meta.state.tn.1 / Leon Starr / Version 0.1.0 / 22-3-27 in progress_

This technical note is motivated by a proposal submitted to the Shlaer-Mellor Commons. As originally written, it reads as follows:

---

_The creation state has always been a bit anomalous. The behaviour of the creation state entry action is class-based (since no instance exists at this point) whereas all other states have instance-based entry actions. With the addition of synchronous behaviour on classes (functions, operations) a creation state is no longer necessary. Creation occurs in a synchronous operation (where identifier, appropriate attributes and initial state can be set). The newly created instance is then ready to receive events directed to that instance and all the states of the state model have instance-based behaviour. The initial state could have an entry action associated with it but that action is not executed on creation. If the state model ever returns to that state then the entry action would be executed. More than one state of the state model could be used as the initial state in a creation operation. By extension creation events are no longer required either._

---

Before diving in, let's clarify terms and elements of the instance creation process. 

Shlaer-Mellor (SM) specifies two ways to create an instance in both OOA96 and Mellor-Balcer: asynchronous and synchronous. SM also introduced the corresponding terms 'self created' and 'non-self created', but they never gained traction so we'll ignore them here.

With synchronous creation, a [[Creation Action]] is invoked within an [[Activity]]. This Action is synchronous because the target instance is guaranteed to be created upon completion of the creation action. In fact, the action returns a reference to the newly created instance.

Shlaer-Mellor used the term 'object' in OOA96. This term may lead to varied interpretation when considering real world entities modeled as one or more levels of specialization. Here I am using the term 'instance' to refer to an instance of one, and only one [[Class]]. If you consider the table view of a populated Class, the term 'instance' refers to a row in that table.

With asynchronous creation, a signal is generated with a specified Class destination. Other than this specification, there is nothing special about the signal as it is ultimately delivered to an instance just like any other signal. It's just that the instance has to be created first by the MX (model execution) domain. That said, the [[Creation Event]] corresponding to that signal is a special kind of [[Event]] as we'll explore below.

#### Instance creation requirements

Here in the Model Integration/Model Realization camp, we take a strictly relational view of instance creation. We believe this view is consistent with the intended application of relational theory originally envisioned by SM. The following relational rules are observed:

1. Every attribute has a meaningful value at all times. Despite many SQL implementations, relational theory itself does not permit NULL assignment.
2. A referential attribute is constrained (at all times) such that its value corresponds to the same value of a referenced attribute for some instance.
3. To create an instance all initial attribute values (referential and non-referential) must be determined at the time of creation.

#### Three questions

In evaluating the stated proposal, there are at least three things to consider:

1. With respect to the subject matter being modeled, is there any meaningful distinction between either method of creation? In other words, if a model that specifies asynchronous creation is recast to specify synchronous creation, does that model specify a different system? In other words, were we to hand simulate the models would we find that the system behaved differently in each case in a way that supported distinct functional requirements?

2. Do the two creation methods necessarily result in distinct implementations? In other words, are there circumstances where an asynchronous creation specification would require an implementation different than one specified with an equivalent synchronous creation specification? And by 'equivalent' I mean a faithful recasting of the asynchronous method into the synchronous method.

3. Are there circumstances where one method of creation better communicates and clarifies the desired system behavior better than the other even if items 1 and 2 above show that the two methods are entirely equivalent?

We'll use concrete and at times contrived examples as a basis for exploration of these questions.

#### Asynchronous Creation

Here's a simple example of Asynchronous Creation taken from an autonomous driving example:

[[images/state-tn1/10-asynch-creation.png]]

The instance being created is an association class. To ensure its referential attributes are initialized two instances (self, implicit) and `next dl` (next driving lane, explicit) are supplied with the assumption that a built in operation will fill in the referential attribute values.  



Asynchronous creation is called self creation in OOA96. MB calls it asynchronous creation. I will stick to the MB terminology as it appears to be the most common.

This method involves sending a signal from some [[Activity]] along with the following information:
* Event parameters
* Initialization values for any attributes that cannot be determined by attribute or type defaults specified elsewhere
* Instances to be referenced on specific relationships so that the values of any referential attributes can be determined

In Scrall, for example we might say in our `Toaster` state model:

    Make toast( bread : .bagel ) ->* Toast( heat: .medium ) &R1

The components being: <signal name>( <event_params> ) CREATION_SIGNAL_SYMBOL <class_name>( <non-referential initial attribute values> ) REF_SYMBOL<rnum> <referenced instance>

(The referenced instance at the end is not required since self is assumed by default. So we relate the new instance to our Toaster instance. And the dot notation designates enumeration values)


We use this method when the source of the creation signal does not need to have an instance created immediately. It may synch up with that instance at a future point in time.

A signal is issued with enough information to create the target instance with all attributes, including referential attributes, with initial values. The signal may also specify the initial state.

The MX domain then ensures that the instance is created and triggers a transition into the initial state with any parameters supplied by the creation signal.

The activity associated with the initial state is executed since there is a transition into the state.

[[images/state-subsystem/tn1/asynch-10.png]]


#### Synchronous Creation

Here a create action is executed which supplies the initial attribute values and may specify the target state.

The instance is created in this state which means that any activity in the target state will not be executed. Note that re-entry into the state after creation would trigger that activity.

[[images/state-subsystem/tn1/synch-10.png]]
