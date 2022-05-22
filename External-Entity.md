An External Entity (EE) represents an interface to an external Domain.

There are various approaches to defining External Entities. One possibility is to define an interface as a proxy for another Domain or portion of a Domain. This is the approach described in [\[MB\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources#mb-executable-uml-a-foundation-for-model-driven-architecture-stephen-mellor-mark-balcer-addison-wesley-2002).

A possibly more promising approach for External Entities defined within a Modeled Domain, is to establish each External Entity as a proxy for a Class within the defining Modeled Domain. This approach is described in detail in [\[EE\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources#ee-notes-on-external-entities-in-xuml-organizing-and-understanding-bridging).

### Identifiers
1. Name + Domain
2. Alias + Domain

### Attributes

#### Name

A descriptive name. In some cases this name matches the name of the Domain where the EE is defined. For example, an EE named `Signal IO` might be a proxy for the entire `Signal IO` Domain.
Alternatively, the name could represent a subset of a Domain's capabilities such as `User Panel Interface` and `Cabin Control`, both rooted in the example `Signal IO` Domain.

**Type:** External Entity Name, based on Name

### Alias

A shorter name for convenience such as `SIO` for an EE named `Signal IO`

**Type:** Alias Name, based on Name