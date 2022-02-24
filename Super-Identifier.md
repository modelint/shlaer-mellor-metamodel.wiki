A Super Identifier is simply an Irreducible Identifier with one or more additional Attributes taken from the same Class.

The name 'Super' is taken from the term 'Superkey' defined in relational theory [\[RTCP\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources#rtcp-relational-theory-for-computer-professionals-cjdate). All the same functional dependency properties that apply to an Irreducible Identifier also apply to a Super Identifier.

In almost all cases, we can safely ignore the potential Super Identifiers since we don't generally make use of them.

But there are cases, especially in a constrained loop like the Student-Professor example from [\[OOA96\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources#ooa96-the-ooa96-report-sally-shlaer-neil-lang) that benefit by designation of some particular Super Identifier.

In the following examples we want to model the university where each Student may choose an advising Professor who works in the same Department as the Student's major.

In this first example, we enforce the constraint by numbering both Students and Professors locally within each Department.

[[images/class-attribute-subsystem/super-identifier-10.png]]



Now we can simplify by calling out a Super Identifier and then using it to formalize one of the Associations as shown:

[[images/class-attribute-subsystem/super-identifier-20.png]]

[[images/class-attribute-subsystem/super-identifier-30.png]]

