To instantiate a real world entity that participates in one or more Generalizations, it is necessary to instantiate multiple Facets.

In the simplest case, only one Generalization is involved requiring a single Superclass instance and a single Subclass instance.

Incomplete objects are illegal in miUML, so it is always necessary to leave a complete Object or no Object at the conclusion of a runtime transaction.  (It is up to the modeler to organize processing into adequately independent transactions).  It is not okay, to create a Superclass instance and then omit the required Subclass instance or vice versa.

If an object can migrate to a different specialization (change its Subclass), it is necessary to ensure that enough new Instances are created to end up with a complete Object while ensuring that all all Instances pertinent only to the prior specialization are deleted.  In the single Generalization case, this simply means creating one new Subclass instance and deleting one old Subclass instance.

It gets a bit more interesting when multiple Generalizations are interconnected as shown.
