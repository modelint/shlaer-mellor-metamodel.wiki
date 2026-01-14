Any given Domain in a System must interact with one or more external Domains.

Each external Domain plays the role of either a client or service.

Within any given Domain, an _external entity_ (EE) represents a bundle of related interactions with an external Domain.

If this bundle represents all interactions with that other Domain, the EE is effectively a proxy for that Domain.

In the Elevator Case Study, the `TRANS` External Entity appears in the `Elevator Management` application Domain as a proxy for the `Transport` service Domain.  All interactions with the `Transport` Domain from the perspective of the `Elevator Management` Domain are represented by the `TRANS` External Entity.


In doing so, an EE has access to the identity of any given instance of the represented class. So any Operation 
invoked on an EE by the represented Class need not supply identifier values as explicit parameter values.

Historically, there have been various approaches to defining and using External Entities. For example,
[\[MB\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources#mb-executable-uml-a-foundation-for-model-driven-architecture-stephen-mellor-mark-balcer-addison-wesley-2002)
describes the approach of defining an interface 
as a proxy for another Domain or portion of a Domain.

Our approach is to define each External Entity as a proxy for a Class in the same Domain. The approach is described 
in detail in 
[\[EE\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources#ee-notes-on-external-entities-in-xuml-organizing-and-understanding-bridging).

Key benefits of this approach is the support of implicit bridging, conditional EE inclusion during debugging, and 
eliminating the need for domain operations. See the referenced document for more details on these features.

### Identifiers
1. Name + Domain

### Attributes

#### Name

The name is typically a shorter, capitalized version of the represented Class.

**Type:** External Entity Name, based on Name