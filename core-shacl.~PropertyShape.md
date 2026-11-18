*Class*

# Property Shape

A shape that constrains the values of a single property (named by path) on the nodes its enclosing NodeShape targets.

[Class](core-rdf.~Class)

- **Subclass Of:** [Shape](core-shacl.~Shape)

## Referenced by

### ← Domain

- [Class](core-shacl.class) — The class that each value of the property must be an instance of.
- [Datatype](core-shacl.datatype) — The datatype that each value of the property must carry (e.g. xsd:string).
- [Disjoint](core-shacl.disjoint) — A property whose values on the focus node share none with the values the path reaches from it: each value in both is a violation. With a sequence path it keeps…
- [Flags](core-shacl.flags) — Optional regular-expression flags applied to pattern (e.g. "i").
- [Has Value](core-shacl.hasValue) — A value the property must have: at least one of its values equals this one. Here the value is a named individual (an enumeration member, a registered entry),…
- [In](core-shacl.in) — The closed set of permitted values for the property, as an rdf:List. Generated as a literal union type.
- [Max Count](core-shacl.maxCount) — Maximum number of values for the property. maxCount = 1 makes the property single-valued; greater than 1 or unspecified means a list.
- [Max Exclusive](core-shacl.maxExclusive) — Exclusive upper bound for numeric values. A value equal to it is a violation.
- [Max Inclusive](core-shacl.maxInclusive) — Inclusive upper bound for numeric values.
- [Max Length](core-shacl.maxLength) — Maximum string length of each value.
- [Min Count](core-shacl.minCount) — Minimum number of values for the property. minCount \>= 1 makes the property required (generated as non-optional); 0 or unspecified means optional.
- [Min Exclusive](core-shacl.minExclusive) — Exclusive lower bound for numeric values. A value equal to it is a violation.
- [Min Inclusive](core-shacl.minInclusive) — Inclusive lower bound for numeric values.
- [Min Length](core-shacl.minLength) — Minimum string length of each value.
- [Node Kind](core-shacl.nodeKind) — The kind of node every value of the property must be — a reference, an embedded resource, or a literal. Coarser than datatype/class and orthogonal to both:…
- [Path](core-shacl.path) — The path whose values this PropertyShape constrains: a property, for the values of that predicate on the focus node; a path expression written inline, an…
- [Pattern](core-shacl.pattern) — A regular expression every value of the property must match.
- [Qualified Max Count](core-shacl.qualifiedMaxCount) — The most values of the property that may conform to the qualified value shape: qualifiedMaxCount 1 with a shape selecting on a region says at most one value…
- [Qualified Min Count](core-shacl.qualifiedMinCount) — The fewest values of the property that must conform to the qualified value shape. Requires qualifiedValueShape. Mirrors sh:qualifiedMinCount.
- [Qualified Value Shape](core-shacl.qualifiedValueShape) — A shape that each value of the property is checked against, so that qualifiedMinCount and qualifiedMaxCount can bound how many of the values conform to it.…

### ← Range

- [Property](core-shacl.property) — A PropertyShape that constrains one of the target class's properties.

---

*Generated from kanonak.org/core-shacl@1.9.0/PropertyShape. Edit the package, not this page.*
