A _parameter_ is a data item transmitted or received by some metamodel construct.

Two usages of Parameter are of particular interest in the Event Subsystem: Event Signature and Activity Input Set.

#### Event Parameter

_An event parameter is a data item passed along with an event._ [\[MB\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources#mb-executable-uml-a-foundation-for-model-driven-architecture-stephen-mellor-mark-balcer-addison-wesley-2002)

#### Activity Input Set

The input to a State's Activity defines a set of required data items that must always be supplied by some event parameter.

For example, an Activity in some State on an `Aircraft` State Model that locates reachable landing `Airports` may require a `current max range` parameter.

### Identifiers
1. Name + Signature + State model + Domain

### Attributes

#### Type
The parameter's data type.

**Type:** Type Name