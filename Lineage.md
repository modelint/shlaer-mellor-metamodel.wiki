To instantiate a real world entity that participates in one or more Generalizations, it is necessary to instantiate multiple Facets.

For example, an aircraft in the real world is instantiated in our example model as two instances, `Aircraft` and `Fixed Wing Aircraft`.

In the simplest case, only one Generalization is involved requiring a single Superclass instance and a single Subclass instance.

Incomplete entities are illegal. So it is always necessary to leave a complete entity or no entity at the conclusion of a runtime transaction.  (It is up to the modeler to organize processing into adequately independent transactions).  It is not okay, to create a Superclass instance and then omit the required Subclass instance or vice versa.

If an entity can migrate to a different specialization (change its Subclass), it is necessary to ensure that enough new Instances are created to end up with a complete Object while ensuring that all all Instances pertinent only to the prior specialization are deleted.  In the single Generalization case, this simply means creating one new Subclass instance and deleting one old Subclass instance.

It gets a bit more interesting when multiple Generalizations are interconnected as shown.

[[images/relationship-subsystem/lineage-10.png]]
