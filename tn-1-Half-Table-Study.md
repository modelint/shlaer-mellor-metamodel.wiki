_mint.sm-meta.system.tn.1 / Leon Starr / Version 0.1.0 / 22-6-5 in progress_

This note explores the concepts first defined in [\[BB94\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources#bb94-building-bridges-a-preliminary-report) to some real world as well as contrived modeling examples.

The purpose of this note is to discover a minimal set of metamodel elements necessary to support those concepts. We would like to boil down the minimal set of data necessary to specify both implicit and explicit bridging systematically.

---

We're going to start with an animation system example. In this example, the application domain defines a stage where various objects with animatable properties can be positioned. A light source class, for example, might have attributes such as color temperature and intensity. A shape class could have its size and texture changed. A camera class might have a focus and zoom setting. Numerous other attributes exist, but this should be enough for our exercise.

The Scene Application domain defines the kinds of things that can be animated, their properties, and their various structural relationships, filters affixed to a camera, for example. The Scene Application will take on the role of a client domain with respect to an Animation service domain.

The Animation domain views the world as a big set of parameters, a timeline and a series of keyframes. It doesn't know the difference between a light, camera, and a shape. This domain just sees property values varying over time. Here we see the two domains and a client service relationship.

[[images/bridge-subsystem/tn-1-10.png]]

Now let's take a look at an excerpt of the Animation domain's class diagram:

[[images/bridge-subsystem/tn-1-20.png]]

And here are a few classes in the Scene Application having one or more attributes each that can be animated:

[[images/bridge-subsystem/tn-1-30.png]]

Now let's see how a given use case would work across both of these domains.

A user creates a new animation. It's going to be very simple. It will consist of a single instance of Light (in the application domain), a single instance of Camera and two instances of Shape. The identifiers of each are `H2-S3` for the Light instance, `CAM1-STG3` for the Camera instance and `S1` and `S2` for the two Shape instances.

We create these instances primarily in the Scene Application. You can imagine a user interface that let's us create instances putting them in various locations on a stage. Now we haven't shown x,y,z locations, stages, and so forth in our application excerpt since all we care about are a very small subset of animatable attributes and we're ignoring the structural rules that would be enforced in the Scene Application, like how many filters you can put on a Camera, etc.

Now, I said 'primarily' since the Animation domain does get involved a bit. Let's take a look at things from the perspective of that service domain.

A movie consists of some number of Actors each having one or more Parameters. The values of these Parameters change over the course of the movie. Consider just one Actor and one Parameter in a movie. Let's say the Actor corresponds to some instance of Light in the Scene Application. That Actor would be associated with two Parameters, Intensity and Color. Each of these Parameters corresponds to an attribute value of some instance of the Light class in the application.

When a new instance of Actor is created, it creates an Event for each of its Parameters at time zero in the Movie. A default value is set for each based on its Parameter Type. Doing nothing else, the Actor will hold these same values for the duration of the movie. Let's assume our movie runs for 10 seconds.

[[images/bridge-subsystem/tn-1-40.png]]

The values associated with the Scene up at the top are driven from the animation. The time cursor is sitting at 0:00 where the default values have been set. So these values are reflected as the current values of the attributes of the single Light instance. If we move the time cursor forward, those values won't change since we haven't created any Events on the timeline. So let's do that now.

We move the time cursor forward to, let's say, 7 sec and increase the Intensity value to 10. Intensity runs on a scale from 1 to 10 in this application. At the current time slice, we see that the intensity value of the Light instance is 10.

[[images/bridge-subsystem/tn-1-50.png]]

Now we move the time cursor back to 4 seconds and we see that the Actor's Intensity value has been interpolated to an intermediate value of `7.86`. Again, the values at the current time are reflected back into the application domain.

[[images/bridge-subsystem/tn-1-60.png]]

### Mapping the components across the bridge

That's the example, now let's consider what sort of mappings are required to enable the bridge between our two domains.

First let's define a few terms and start building our bridging model.

Bridging essentially maps metamodel elements such as class, attribute, state, etc in one domain to corresponding elements in another domain across a Bridge.

A Bridge is simply a dependence between one Domain playing the role of a Client Domain and the other a Service Domain.

A Bridge Element is some metamodel element that participates in a Bridge for some mapping purpose. So a rough model sketch looks like this:

[[images/bridge-subsystem/tn-1-70.png]]

This model says that a metamodel element that can possibly be mapped across a Bridge is a Bridge Element. If that Bridge Element is actually mapped, it defines a Join Point on either the client or service side of the Bridge. A Client Facing Join Point (on the service side) represents one or more Service Facing Join Points (on the client side).

That mapping, by the way, is associated with some specific purpose indicated by a marking. In our example, we mark certain classes in the Scene Application client to be represented as instances of Actor Type in the Animation service domain. The purpose of this is to register known animatable entities, so we'll call it the animatable entity marking. We say "marking" since we can imagine marking a subset of classes in the Scene Application domain as animatable entities.

## Class to Instance

Our first mapping is from those classes in the application domain that are to be animated. We want to create an instance for each in the `Actor Type` class.

Specifically, we want each class name of a marked class (Animatable Entity marking) in the Scene Application domain (client) to be a value of Actor Type.Name attribute for some instance of the Actor Type class.

Now there is no metamodel element for a class name, but we do have [[Class]], and that provides Class.Name, so that's the Bridge Element of interest on the client side.

On the service side we are interested in Actor Type.Name which happens to be an identifier. This is no coincidence, it has to be an identifier, otherwise we don't guarantee a separate instance per class in the client. The most specific Bridge Element would actually be [[Identifier Attribute]]. Since we don't want to map the Class.Name to multiple Identifier Attributes, we won't use Identifier. It's one specific Identifier Attribute that we need to target, and it really needs to also be the whole Identifier, i.e. a single attribute identifier.

To do this, we designate the animatable classes and choose the `Actor Type.Name` identifier attribute.

The name of each designated class in the client domain, the application, will become a value of a new instance in the Animation service domain.

An implicit bridge is a mapping between a Service Facing Bridge Element in a Client Domain and a Client Facing Bridge Element in a Service Domain.

As we explore mappings we may discover that there are different types of Bridge Elements based on the kinds of information they require. Supplying an identifier or not, for example.

In our first example bridge, the Service Facing Bridge Element (SFBE) is Class. Right, forgot to mention that a Bridge Element is a generalization of several metamodel classes. In this case the BE subclass is [[Class]].

We'll call the mapping from an SFBE to a CFBE a Join Point.

When a Class is a BE we really have only one piece of information to draw and that's the Class.Name. Actually, we could also maybe use the Class.Cnum, but let's put that aside for now.

In our example we have the class names `Light`, `Shape`, and `Camera`.

Now our CFBE in the Service Domain is an [[Identifier Attribute]]. This also leads us to a Class, Attribute, and Identifier in the Service domain. In our example, the Identifier Attribute is going to be `Actor Type.Name`. Since its corresponding Identifier has no other Attributes, we have a single identifier attribute Identifier which, is probably what we will always want.

Each instance of Actor Type must take its Name value from some designated animatable Class's Name in the Client Domain.











