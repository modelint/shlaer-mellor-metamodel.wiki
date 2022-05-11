In the simplest terms, an instance of a Subclass can be migrated so that it becomes an instance of a different Subclass in the same Generalization.

This is referred to as a reclassify operation in [\[MB\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources#mb-executable-uml-a-foundation-for-model-driven-architecture-stephen-mellor-mark-balcer-addison-wesley-2002).

We choose to use the term 'migrate' synonymous with 'reclassify'.

Here is a simple example where an instance of B migrates to the C Subclass in `R1`. The Migrate Action must delete the C Facet and create a C Facet retaining the reference to the A Superclass instances in the process.

Now consider multiple adjacent Generalizations. In the example below we add in Generalizations `R2` and `R3`.

Both the `G` and `B` Facets must be deleted with both the `C` and `E` Facets created.