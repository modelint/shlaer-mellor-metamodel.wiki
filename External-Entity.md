Any given Domain in a System must interact with one or more external Domains.

Each external Domain plays the role of either a client or service.

Within any given Domain, an _external entity_ (EE) represents a bundle of related interactions with an external Domain.

If this bundle represents all interactions with that other Domain, the EE is effectively a proxy for that Domain.

In the Elevator Case Study, the `TRANS` External Entity appears in the `Elevator Management` application Domain as a proxy for the `Transport` service Domain.  All interactions with the `Transport` Domain from the perspective of the `Elevator Management` Domain are represented by the `TRANS` External Entity.


### Identifiers
1. Name + Domain

### Attributes

#### Name

The name is typically a shorter, capitalized version of the represented Class.

**Type:** External Entity Name, based on Name