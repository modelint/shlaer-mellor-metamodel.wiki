An External Entity (EE) is a proxy for a set of services defined and either modeled or implemented in an external Domain.

It can be a proxy for an entire Domain, or a subset of services provided by that Domain.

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