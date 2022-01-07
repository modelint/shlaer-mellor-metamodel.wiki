*A Bridge is a layering dependency between Domains. One Domain makes the assumptions, and other Domains take those assumptions as requirements.* [\[MB\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources)

There are a few ideas associated with the Bridge concept. From an analysis perspective, a dependency is established in the context of a project such that a Domain playing the role of client requires the capabilities of a Domain playing the role of service. In fact, a Domain may play a different role on each Bridge, so the same Domain may be a client on one Bridge and a service on another.

[[images/domain-subsystem/bridge-10.png]]
