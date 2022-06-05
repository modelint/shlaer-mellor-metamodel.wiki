_mint.sm-meta.system.tn.1 / Leon Starr / Version 0.1.0 / 22-6-5_

This note explores the concepts first defined in [\[BB94\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources#bb94-building-bridges-a-preliminary-report) to some real world as well as contrived modeling examples.

The purpose of this note is to discover a minimal set of metamodel elements necessary to support those concepts. We would like to boil down the minimal set of data necessary to specify both implicit and explicit bridging systematically.

---

We're going to start with an animation system example. In this example, the application domain defines a stage where various objects with animatable properties can be positioned. A light source class, for example, might have attributes such as color temperature and intensity. A shape class could have its size and texture changed.