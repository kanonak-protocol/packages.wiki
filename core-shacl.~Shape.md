*Class*

# Shape

The base class of shapes. A shape carries constraints; concrete shapes are either a NodeShape (constraining a node/class) or a PropertyShape (constraining the values of one property on a node).

[Class](core-rdf.~Class)

- **Subclass Of:** [Resource](core-rdf.~Resource)

## Referenced by

### ← Domain

- [Message](core-shacl.message) — Human-readable text used as the validation error when a constraint on this shape is violated. Emitted into generated validators.
- [Severity](core-shacl.severity) — The severity a violation of this shape carries in a validation report. Defaults to Violation when absent. Mirrors sh:severity.

### ← Range

- [Qualified Value Shape](core-shacl.qualifiedValueShape) — A shape that each value of the property is checked against, so that qualifiedMinCount and qualifiedMaxCount can bound how many of the values conform to it.…
- [Source Shape](core-shacl.sourceShape) — The shape whose constraint produced this finding. Absent when no shape did: a key violation comes from a class's owl.hasKey. Mirrors sh:sourceShape.

### ← Subclass Of

- [Node Shape](core-shacl.~NodeShape) — A shape that targets a class (via targetClass) and groups the PropertyShapes that constrain that class's properties.
- [Property Shape](core-shacl.~PropertyShape) — A shape that constrains the values of a single property (named by path) on the nodes its enclosing NodeShape targets.

---

*Generated from kanonak.org/core-shacl@1.8.0/Shape. Edit the package, not this page.*
