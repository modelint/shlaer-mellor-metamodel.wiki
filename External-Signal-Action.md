_Signals can be defined for external entities..._ [\[MB\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources)

We have moved on to an implicit bridging solution that does not require the concept of an external entity in our metamodel.

Nonetheless, we retain the notion of a signal generated locally, but handled externally in some other Domain. We call this an [[External Signal]] defined  by an [[External Event Specification]] and an [[External Signature]].

The External Signal Action fills out the signature parameter values and then signals its availability to whatever mechanism we use to map that External Event over to a conterpart instance of the originating class in the target Domain(s). So we get the effect of issuing an asynchronous signal to an unknown (as far as the originating domain is concerned) external service.

The originating domain must define the associated [[External Event Specification]] on some [[Class]] which may or may not have a [[Lifecycle]] defined on it. It is then up to the bridge wiring to map the sending [[Instance]] to the corresponding modeled or realized element in the target [[Domain]].

### Identifiers
1. Action + Activity + Domain

### Attributes

No non-referential attributes