*Class*

# Constraint Component

The closed set of constraint kinds this scoped vocabulary evaluates. One member per constraint parameter, named after its W3C counterpart (a SHACL constraint parameter, or the OWL 2 key axiom owl:hasKey), so a ValidationResult can state by URI exactly which constraint failed. Mirrors sh:ConstraintComponent.

[Class](core-rdf.~Class)

- **Subclass Of:** [Resource](core-rdf.~Resource)

## Instances (20)

- [Class Constraint Component](core-shacl.~ClassConstraintComponent) — A class violation. Mirrors sh:ClassConstraintComponent.
- [Closed Constraint Component](core-shacl.~ClosedConstraintComponent) — A closed-shape violation - the focus node carries a property the shape does not declare. Mirrors sh:ClosedConstraintComponent.
- [Datatype Constraint Component](core-shacl.~DatatypeConstraintComponent) — A datatype violation. Mirrors sh:DatatypeConstraintComponent.
- [Disjoint Constraint Component](core-shacl.~DisjointConstraintComponent) — A disjoint violation - a value the path reaches is also a value of the named property on the focus node. Mirrors sh:DisjointConstraintComponent.
- [Expression Constraint Component](shacl-expressions.~ExpressionConstraintComponent) — An expression constraint's violation: the expression yielded something other than true for the focus node, or couldn't be evaluated. Mirrors…
- [Has Key Constraint Component](core-shacl.~HasKeyConstraintComponent) — A key violation - two distinct named instances of a class, or of its subclasses, share a value for every property in the class's owl.hasKey, within the…
- [Has Value Constraint Component](core-shacl.~HasValueConstraintComponent) — A hasValue violation - no value of the property equals the required value. Mirrors sh:HasValueConstraintComponent.
- [In Constraint Component](core-shacl.~InConstraintComponent) — An in (closed value set) violation. Mirrors sh:InConstraintComponent.
- [Max Count Constraint Component](core-shacl.~MaxCountConstraintComponent) — A maxCount violation. Mirrors sh:MaxCountConstraintComponent.
- [Max Exclusive Constraint Component](core-shacl.~MaxExclusiveConstraintComponent) — A maxExclusive violation. Mirrors sh:MaxExclusiveConstraintComponent.
- [Max Inclusive Constraint Component](core-shacl.~MaxInclusiveConstraintComponent) — A maxInclusive violation. Mirrors sh:MaxInclusiveConstraintComponent.
- [Max Length Constraint Component](core-shacl.~MaxLengthConstraintComponent) — A maxLength violation. Mirrors sh:MaxLengthConstraintComponent.
- [Min Count Constraint Component](core-shacl.~MinCountConstraintComponent) — A minCount violation. Mirrors sh:MinCountConstraintComponent.
- [Min Exclusive Constraint Component](core-shacl.~MinExclusiveConstraintComponent) — A minExclusive violation. Mirrors sh:MinExclusiveConstraintComponent.
- [Min Inclusive Constraint Component](core-shacl.~MinInclusiveConstraintComponent) — A minInclusive violation. Mirrors sh:MinInclusiveConstraintComponent.
- [Min Length Constraint Component](core-shacl.~MinLengthConstraintComponent) — A minLength violation. Mirrors sh:MinLengthConstraintComponent.
- [Node Kind Constraint Component](core-shacl.~NodeKindConstraintComponent) — A nodeKind violation. Mirrors sh:NodeKindConstraintComponent.
- [Pattern Constraint Component](core-shacl.~PatternConstraintComponent) — A pattern violation. Mirrors sh:PatternConstraintComponent.
- [Qualified Max Count Constraint Component](core-shacl.~QualifiedMaxCountConstraintComponent) — Too many values of the property conform to the qualified value shape, or a value's conformance could not be decided in the scope. Mirrors…
- [Qualified Min Count Constraint Component](core-shacl.~QualifiedMinCountConstraintComponent) — Too few values of the property conform to the qualified value shape, or a value's conformance could not be decided in the scope. Mirrors…

## Referenced by

### ← Range

- [Source Constraint Component](core-shacl.sourceConstraintComponent) — WHICH kind of constraint failed, as a reference to a ConstraintComponent member — the discriminant that makes a report operable without parsing messages.…

---

*Generated from kanonak.org/core-shacl@1.9.0/ConstraintComponent. Edit the package, not this page.*
