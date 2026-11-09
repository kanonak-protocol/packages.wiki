*Class*

# Ordered Comparison

Abstract intermediate. A two-operand boolean comparison whose ordering comes from a declared transitive property rather than numeric magnitude. Operands are resource references compared by canonical identity (publisher + package + name; version ignored), the same identity rule as Equals. Evaluators receive the property's transitive closure as evaluation context supplied by the caller; they never resolve packages or compute the closure themselves. Not directly instantiable; authors instantiate IsAtLeast or Dominates.

[Class](core-rdf.~Class)

- **Subclass Of:** [Binary Comparison](transformations.~BinaryComparison)

## Referenced by

### ← Domain

- [Via Property](transformations.viaProperty) — The owl.TransitiveProperty whose transitive closure defines the ordering this comparison consults. Required.

### ← Subclass Of

- [Dominates](transformations.~Dominates) — The strict variant of IsAtLeast. Returns true only when compareLeft reaches compareRight through viaProperty's transitive closure; the same member on both…
- [Is At Least](transformations.~IsAtLeast) — Returns true when compareLeft is the same member as compareRight, or reaches it through viaProperty's transitive closure. Reflexivity lives in the operator,…

---

*Generated from kanonak.org/transformations@3.21.0/OrderedComparison. Edit the package, not this page.*
