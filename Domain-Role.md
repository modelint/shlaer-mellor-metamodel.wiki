Consider three Domains taken from the Elevator Case Study: `Transport`, `UI`, and `Signal IO`.

Given the domain diagram below, we have the following Domain Roles:

    Elevator Management as client, UI as service, Transport as service, Transport as client, SIO as service, UI as client

Notably missing is Elevator Management as service and Signal IO as client, as they do not play these roles in this System.

### Identifiers
1. Domain + Role

### Attributes

#### Role

This is an enumeration of the only two possibilities.

**Type:** [ client | service ]