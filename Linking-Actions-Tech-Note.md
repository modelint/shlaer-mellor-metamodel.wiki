_mint.sm-meta.action.tn.4 / Leon Starr / Version 0.1.0_

This technical note explores the primitive actions necessary to create, update and delete references to instances on class model relationships.

Andrew Mangogna has written an [excellent paper](https://github.com/modelint/shlaer-mellor-metamodel/blob/main/background-docs/model-realization/rellinks.pdf) laying the foundations for this work. We will begin from these principles and define the necessary actions to incorporate into our action language metamodel.

### Key Principles

#### An instance has a value for each of its attributes at all times

#### An instance reference is simply an identifier value

#### An instance may refer to some other instance by setting the values of its referential attributes

