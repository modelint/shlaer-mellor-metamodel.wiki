_mint.sm-meta.action.td.4 / Leon Starr / 2025-10-22 / Version 0.8.0_

Each attribute of a newly created instance must have a meaningful value. But how do we determine the correct values for each referential attribute? A referential attribute must hold a value that corresponds to a referenced attribute of some instance in the same or some other class. The actions defined in this subsystem take advantage of other metamodel subsystems, such as the [relationship](https://github.com/modelint/shlaer-mellor-metamodel/tree/main/class-metamodel/relationship-subsystem) and [formalization](https://github.com/modelint/shlaer-mellor-metamodel/tree/main/class-metamodel/formalization-subsystem) subsystems to determine the correct values given only a relationship name and one or more sets of instances to reference. Consequently, the system, not the modeler does not set these values. By doing it automatically and systematically we ensure that only the correct values are set for the given type of relationship.

_Finally getting around to writing this one up. I archived the [full subsystem](https://github.com/modelint/shlaer-mellor-metamodel/tree/main/action-language-metamodel/reference-action-subsystem/full%20version%20backup) and am only writing up the portion
that currently populates in the [xuml-populate repo](https://github.com/modelint/xuml-populate). [[Generalization]] relationships are in the full archived subsystem but are not currently populating.  -LS 2026-1-31_

The 🖼️ icon next to any link lets you know that it leads to a potentially useful illustration.

Relationship numbering range: R775-799

#### [Class Diagram](https://github.com/modelint/shlaer-mellor-metamodel/blob/main/action-language-metamodel/reference-action-subsystem/ref-action.pdf)

##### Class descriptions
+ [[From Ref Instance]]
+ [[New Associative Reference Action]]
+ [[New Reference Action]]
+ [[New Simple Reference Action]]
+ [[P Ref Instance]]
+ [[Reference Action]]
+ [[Referenced Instance]]
+ [[T Ref Instance]]
+ [[Target Ref Instance]]
+ [[To Ref Instance]]
+ [[Update Reference Action]]


##### Relationship descriptions
+ [[R781]]
+ [[R782]]
+ [[R783]]
+ [[R784]]
+ [[R785]]
+ [[R786]]
+ [[R787]]
+ [[R788]]
+ [[R789]]
+ [[R790]]
+ [[R791]]
+ [[R792]]

