A Type defines a set of values and supporting type operations. Any metamodel component that holds a set of values must be typed. Attributes, Parameters, and Data Flows are examples that immediately come to mind.

A Scalar Type is what programmers think of as a 'data type'. It is called a Scalar Type since its internal structure and operations are opaque in a relational context. In a relational context, we just see a value with no discernable internal structure. Consequently, such operations are defined in a typing system orthoganal to the metamodel. In our case, this will be a separate Modeled or Realized Domain. But we do need to keep track of the scalar type names and then correlate them somehow to definitions in a type definition Domain.

