In the simplest terms, an instance of a Subclass can be migrated so that it becomes an instance of a different Subclass in the same Generalization.

This is referred to as a reclassify operation in [\[MB\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources#mb-executable-uml-a-foundation-for-model-driven-architecture-stephen-mellor-mark-balcer-addison-wesley-2002).

We choose to use the term 'migrate' synonymous with 'reclassify' as we think it stands up better when considering multiple adjacent Generalizations.

Here is a simple example where an instance of `B` migrates to the `C` Subclass in `R1`. The Migrate Action must delete the `B` Facet and create a `C` Facet retaining the reference to the A Superclass instances in the process.

In Scrall, we could write the action like this:

    a1 >> C // migrate the instance in variable a1

In fact, multiple instances can be migrated as well, so let's say we would like to migrate all instances of `B` to `C`. We could do this:

    A(*) >> C // migrate all instances of A

Now consider multiple adjacent Generalizations. In the example below we add in Generalizations `R2` and `R3`.

Both the `G` and `B` Facets must be deleted with both the `C` and `E` Facets created.

From the modeler's perspective