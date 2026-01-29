A Delegated Event will always be defined on some Class playing at least one Superclass role. (Otherwise the event couldn't be delegated)

Each Superclass role specifies a Generalization and the Delegated Event is forwarded to a Subclass in each of these Generalizations. Unless the originating Class is participating in a 'compound generalization' [\[MB\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources#mb-executable-uml-a-foundation-for-model-driven-architecture-stephen-mellor-mark-balcer-addison-wesley-2002), there will only be one forwarding direction.

### Identifiers

1. Delegated event + Superclass + Generalization + Domain

### Attributes

No non-referential attributes