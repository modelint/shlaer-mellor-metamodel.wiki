_mint.sm-meta.system.tn.10 / Leon Starr / Version 0.1.0 in progress / 22-7-5_

Here we map one or more classes in the client domain to a single class in the service domain.

The modeler specifies a join point that maps the classes.

An empty correspondence table must be generated where correlated instances will be entered.

If a system is initialized with a static population, that table is filled in during system initialization. Afterward, the population never changes. This means that we can safely assume that any instance lookup will yield a valid instance reference.

If instances of the mapped classes are created and deleted during runtime, the the table may be initially empty.