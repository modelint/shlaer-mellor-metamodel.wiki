_mint.sm-meta.state.tn.1 / Leon Starr / Version 0.3.1 / 22-4-9 in progress_

This technical note is motivated by a proposal submitted to the Shlaer-Mellor Commons. As originally written, it reads as follows:

---

_The creation state has always been a bit anomalous. The behaviour of the creation state entry action is class-based (since no instance exists at this point) whereas all other states have instance-based entry actions. With the addition of synchronous behaviour on classes (functions, operations) a creation state is no longer necessary. Creation occurs in a synchronous operation (where identifier, appropriate attributes and initial state can be set). The newly created instance is then ready to receive events directed to that instance and all the states of the state model have instance-based behaviour. The initial state could have an entry action associated with it but that action is not executed on creation. If the state model ever returns to that state then the entry action would be executed. More than one state of the state model could be used as the initial state in a creation operation. By extension creation events are no longer required either._

---

Before diving in, let's clarify terms and elements of the instance creation process. Here and there I will replace some of the ancient scroll terminology with more recent UML terms.

Shlaer-Mellor used the term 'object' in OOA96. This term may lead to varied interpretation when considering real world entities modeled as one or more levels of specialization. Here I am using the term _instance_ to refer to an instance of one, and only one class. If you consider the table view of a populated class, the term instance refers to a row in that table.

Shlaer-Mellor (SM) specifies two ways to create an instance in both [\[OOA96\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources#ooa96-the-ooa96-report-sally-shlaer-neil-lang) and [\[MB\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources#mb-executable-uml-a-foundation-for-model-driven-architecture-stephen-mellor-mark-balcer-addison-wesley-2002): asynchronous and synchronous. SM also introduced the corresponding terms _self created_ and _non-self created_. While these last two terms never gained any traction as far as I can tell, they may say more about the analysis distinction we really need to make. In fact, I'm going to go a bit further and propose the term _delegated creation_ as an alternative to self creation to keep the perspective on the initiator.

And by _initiator_, I mean a state activity of a lifecycle (instance based) state machine. OOA96 indicates that this restriction is intended to prevent assigner state machines from being able to create non-associative instances. While I agree with this specific restriction, I am not sure that the authors of OOA96 considered that the rule limiting creation initiation to a lifecycle state machine also prevents class methods, domain operations and ee operations from creating instances. But that's a different discussion that we can sidestep for now.

And by _state activity_ I am referring to the set of zero or more actions executed upon entry to a state. Every state defines an activity, but not every activity defines actions.

Both types of creation rely on some variation of the _create accessor_ defined in chapter 9 of OOA96. A create accessor initializes all attributes of a newly created instance and may or may not set the initial state of that instance (depending on which variation is employed).

#### Synchronous creation definitions

With synchronous creation (non-self creation), the create accessor is invoked within an activity. I'm going to refer to the _synchronous create action_ as the action that invokes any variation of the create accessor directly. This action is synchronous because the target instance is guaranteed to be created upon completion of the action. In fact, the action returns a reference to the newly created instance. This means that the synchronous creation action must block until creation is complete. Assuming no data dependencies, other actions within the same activity may run in parallel and possibly complete while the creation action is blocked.


#### Asynchronous creation definitions

As defined in OOA96 and MB, asynchronous creation (self creation) requires a _creation event_ and a _creation state_. According to OOA96, The creation event 'causes' execution of a creation state's activity. Also, according to OOA96 the activity of a creation state must contain one or more actions that collectively apply the create accessor. OOA96 provides no such example, but MB offers a few examples of creation states. Here's one:

[[images/state-tn1/5-mb-creation-state.png]]

In the above example we see a number of actions initializing the values of the instance's attributes. This includes the initialization of any referential attributes and, hence, required references from the newly created instance. Taken together, these actions constitute a complete create accessor as defined in OOA96. Well, except for the actual instance creation which is implied by the creation state itself.

As indicated in the proposal at the top of this note, both the creation state and creation event have anomalous properties.

The creation state is an ordinary state in the sense that its activity is executed and, upon completion, the newly created instance remains in that state waiting to process any incoming non-creation event. It is anomalous in that the instance does not exist until the creation state activity has been completed. The state also has the unique property that it may not be re-entered by any other transition for reasons made clear in OOA96. In fact, a creation state may only be entered by a special transition which has no source state. When we use UML notation, we make use of the initial pseudo-state transition to illustrate this source-less transition into the creation state. Also, the two create accessor variations defined in OOA96 that specify the state in which the new instance is created may not be invoked by a creation state activity as the state is already determined.

The creation event is even more peculiar.

It behaves like a non-creation event since it triggers transition into a state. Unlike a non-creation event, it may only trigger a transition into a creation state. Consequently, a creation event may only be associated with an initial pseudo-state transition. Furthermore, when a creation event occurs it always triggers an initial pseudo state transition. The ignore and can't happen responses do not apply to creation events. Also, a creation event is not addressed to an instance. A creation event may not be addressed to an assigner state machine. A creation event must specify the name of a class with a modeled lifecycle.

All that said, the desire to deprecate both creation states and events is understandable. In doing so, however, we effectively deprecate asynchronous creation. The next part of this note illustrates why this may lead us to throw the baby out with the bath water.

### In defense of asynchronous creation

Setting aside the peculiarities of creation events and states, let's consider the key properties of the two types of creation.

With synchronous creation, the initiating activity must block until the new instance is created. There are benefits and disadvantages to this fact. The clear benefit is that the initiating state machine knows with certainty that the instance it created exists upon completion of the creation action. In fact, the action returns a reference to the newly created instance. On the downside, the initiating activity cannot exit and proceed with any other tasks until creation is complete. Time and synchronization play out differently in each case. In many cases, the specified system will be similar enough in behavior that the difference won't matter much. In some target platforms though, the results can be greatly magnified depending on how many instances are created at once, and how long it takes to create an individual instance.

Another thing to consider is the whole object-oriented encapsulation idea. When a modeler says that an instance is created asynchronously, the modeler is saying that the initiator is delegating creation of the instance. Elimination of asynchronous creation effectively requires that the initiator get wrapped up in the mechanics of creating an instance that is better suited to create itself. The resultant model has its encapsulation muddied as a consequence.

### Changing the way we delegate creation

Before jumping into our examples, let's rethink how we can specify asynchronous creation.

The first thing we can do is to dispense with the special creation event and replace it with an ordinary event directed at an instance. The purpose of this event will not be to provide initial attribute values. It will just be an event that initiates activity in the newly created instance similar to the one we use after synchronous creation.

The initial attribute values will instead be bundled into an asynchronous creation action. To obtain initial referential attribute values we will make use of an MX domain accessor that examines a relationship and a referenced instance to gather the necessary values. Andrew's paper describes how all this works.

So we provide a normal event to be issued to the newly create instance. We need not address it specifically to the instance since our asynchronous creation action provides context to assure that the signal is directed at the newly created instance. The syntax in Scrall looks like this:

    <event name>( <params> )[qty]

We can dispense with the special creation state and just use an ordinary state. Recall that the SM creation state implies instance creation without any explicit action. We can go further and initialize all of the attributes using the same logic. If we supply the initial values, we can leave it to the MX domain to invoke the create accessor. We can then use the creation event to enter a non-creation state via the creation event.

Instead we combine an ordinary instance directed event with a delegated instance creation specification.

We can dispense with the creation event as it is defined in SM, but we still need a less special event. Rather than supply the initial values, we will send ordinary event parameters. These are not the initial attribute values.

[[images/state-tn1/50-mir-mb-asynch-style.png]]


Let's take a look at two such examples:

[[images/state-tn1/6-SM-asynch-creation.png]]

The example above has been contrived to suit an application where the new instances require a bit of computation. A single instance of `Simulation Environment`
wants to create, let's say ten instances of `Agent`.

While those `Agent` instances are busily creating themselves, we have some computation of our own to do. Why wait?

Once our `Simulation Environment` has entered the `READY FOR AGENTS` state it can check to see if all of the requested `Agent` instances have been created. If not,
we wait.

Keep in mind we could have multiple instances of `Simulation Environment` each creating their own `Agent` set.

This next example is a bit more minimal. Same idea, but this time we are creating a lot more instances.

< recast the examples in the original SM form >

### Rethinking how we specify asynchronous creation

I'm going to argue that the real problem here is not whether or not we should deprecate asynchronous creation or not. The real problem is that we need a simpler mechanism for specifying asynchronous creation that still supports the fundamental SM principles.

Here's how it works.


<< all the stuff above looks good so far >>

---

<< All the stuff below is being reorganized and re-incorporated into the above material >>






With asynchronous (delegated) creation, a signal is generated with a specified Class destination. Other than this specification, there is nothing special about the signal as it is ultimately delivered to an instance just like any other signal. It's just that the instance has to be created first by the MX (model execution) domain. That said, the [[Creation Event]] corresponding to that signal is a special kind of [[Event]] as we'll explore below.

#### Instance creation requirements

Here in the Model Integration/Model Realization camp, we take a strictly relational view of instance creation. We believe this view is consistent with the intended application of relational theory originally envisioned by SM. The following relational rules are observed:

1. Every attribute has a meaningful value at all times. Despite many SQL implementations, relational theory itself does not accommodate NULL as some sort of special value. By definition NULL is not a value and only a value may be assigned to an attribute.
2. A referential attribute is constrained (at all times) such that its value corresponds to the same value of a referenced attribute for some instance.
3. To create an instance, all initial attribute values (referential and non-referential) must be determined at the time of creation.

#### Three questions

In evaluating the proposal to deprecate delegated creation, there are at least three things to consider:

1. With respect to the subject matter being modeled, is there any meaningful distinction between either method of creation? In other words, if a model that specifies asynchronous creation is recast to specify synchronous creation, does that model specify a different system? In other words, were we to hand simulate the models would we find that the system behaved differently in each case in a way that supported distinct functional requirements?

2. Do the two creation methods necessarily result in distinct implementations? In other words, are there circumstances where an asynchronous creation specification would require an implementation different than one specified with an equivalent synchronous creation specification? And by 'equivalent' I mean a faithful recasting of the asynchronous method into the synchronous method.

3. Are there circumstances where one method of creation better communicates and clarifies the desired system behavior better than the other even if items 1 and 2 above show that the two methods are entirely equivalent?

We'll use concrete and at times contrived examples as a basis for exploration of these questions.

#### Asynchronous Creation

Here's a simple example of Asynchronous Creation taken from an autonomous driving example:

[[images/state-tn1/10-asynch-creation.png]]

The instance being created is an association class. To ensure its referential attributes are initialized, the association name and two instances (self, implicit) and `next dl` (next driving lane, explicit) are supplied with the assumption that a built in operation will fill in the referential attribute values.  No initial attribute values are supplied explicitly since these can be determined by default initial values specified on the class diagram. Also, no event parameters are packaged with this particular creation event.

Old style Shlaer-Mellor performed the creation (setting attributes and references) directly in the initial state activity, but our camp sees this activity as architectural and defers it to the MX domain. Only non-initialization activity is performed, such as coordinating with other state machines, for example.

By issuing an asynchronous signal resulting in instance creation, the model is basically saying: 'Go create yourself Driving Lane Change instance, I got other things to do. We'll synch up later, maybe.'

In fact, the `Initialize next maneuver` state generates a signal to self (not shown) and then sits in the `CHANGING DRIVING LANE` state until the new instance reports back, not right after creating itself, but after working through a variety of states leading either to success or failure.

Thus the sending instance entirely delegates creation of the new instance and goes about its business.


#### Synchronous Creation

Here a create action is executed which creates an new instance of `Driving Lane Change` in the newly added `Created` state.

The instance is created directly in this state. Since there no transition into this state occurs at creation time, any activity would not execute.
Note that re-entry into the state after creation could trigger its activity. This usually a bad idea in practice.

[[images/state-tn1/20-synch-creation.png]]

#### Equivalence or not?

Without looking too closely, one could argue that the resultant behavior is identical.

There is a small difference though.

In the asynchronous example, the state machine on the left 'Multi Lane Change Maneuver' can exit its state before the target instance is created. Let's say that it enters a state with a lot of computation. It may be the case that the computation is completed before or during creation of the `Driving Lane Change` instance.

But in the second example, the state machine on the left is stuck in its starting state until the Driving Lane Change instance is created.

#### Contrived Asynchronous Examples

Here is a situation where asynchronous creation might make a difference:

[[images/state-tn1/30-asynch-example.png]]

The example above has been contrived to suit an application where the new instances require a bit of computation. A single instance of `Simulation Environment`
wants to create, let's say ten instances of `Agent`.

While those `Agent` instances are busily creating themselves, we have some computation of our own to do. Why wait?

Once our `Simulation Environment` has entered the `READY FOR AGENTS` state it can check to see if all of the requested `Agent` instances have been created. If not,
we wait.

Keep in mind we could have multiple instances of `Simulation Environment` each creating their own `Agent` set.

This next example is a bit more minimal. Same idea, but this time we are creating a lot more instances.

[[images/state-tn1/40-asynch-example.png]]

In this example we tell one million `Things` to create themselves. Our source state machine doesn't ever synch with those `Things`. It just moves on with its lifecycle, while the creation is in progress, and then eventually deletes itself.

This example is contrived to magnify the issue associated with the creation process itself, and not any other initialization actions. When we are implementing on a single CPU platform the creation process can be fast and predictable. But when creation is on a distributed or massively parallel platform network latencies and other factors may influence the creation process such that we don't want the initiating state machine to lock up while a process that is both potentially time consuming and time variant.

#### Asynchronous creation and delegation

An important idea supported by asynchronous creation is the idea of delegating instantiation. Strategic distribution and encapsulation of class activity is a big part of analysis and modeling.




