_Signals can be defined for external entities..._ [\[MB\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources)

In this metamodel we have moved on to an implicit bridging solution that does not require the concept of an external entity.

Nonetheless,  we retain the notion of a signal generated locally, but handled externally in some other Domain.



 by some counterpart to the class instance that generated the signal.

Our solution to bridging across Domains promotes implicit bridging and has lead to the elimination of external entities from the metamodel.

That said, we do define an external Signal, issued asynchronously like any other Signal except that it is handled by a designated counterpart in some external Domain.

An External Signal Action issues a signal defined on a Lifecycle. T



Here we simply specify the name of some External Entity in our Domain and a signal is delivered to it.

### Identifiers
1. Action + Activity + Domain

### Attributes

No non-referential attributes