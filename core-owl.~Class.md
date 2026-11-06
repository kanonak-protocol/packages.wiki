*Class*

# Class

The class of all OWL classes

[Class](core-owl.~Class)

- **Subclass Of:** [Class](core-rdf.~Class)

## Instances (25)

- [All Different](core-owl.~AllDifferent) — The class of axioms asserting that every member of a list of individuals is pairwise different from every other member. More compact than enumerating O(n^2)…
- [All Disjoint Classes](core-owl.~AllDisjointClasses) — The class of axioms asserting pairwise disjointness over a list of classes. The n-ary counterpart of \`disjointWith\`. Mirrors \`owl:AllDisjointClasses\`.
- [All Disjoint Properties](core-owl.~AllDisjointProperties) — The class of axioms asserting pairwise property-disjointness over a list of properties. The n-ary counterpart of \`propertyDisjointWith\`. Mirrors…
- [Annotation](core-owl.~Annotation) — The class of annotation reifications — used when an annotation itself needs to be annotated (e.g. recording the source of an rdfs:label). Mirrors…
- [Annotation Property](core-owl.~AnnotationProperty) — The class of annotation properties
- [Asymmetric Property](core-owl.~AsymmetricProperty) — The class of asymmetric properties
- [Axiom](core-owl.~Axiom) — The class of reified axioms. Used to attach annotations (provenance, deprecation, etc.) to a specific axiom rather than to one of its entities. Mirrors…
- [Class](core-owl.~Class) — The class of all OWL classes
- [Data Range](core-owl.~DataRange) — The class of OWL data ranges
- [Datatype Property](core-owl.~DatatypeProperty) — The class of datatype properties that relate individuals to data values
- [Deprecated Class](core-owl.~DeprecatedClass) — The class of deprecated classes
- [Deprecated Property](core-owl.~DeprecatedProperty) — The class of deprecated properties
- [Functional Property](core-owl.~FunctionalProperty) — The class of properties that can have at most one value for each individual
- [Inverse Functional Property](core-owl.~InverseFunctionalProperty) — The class of properties that are inverse functional
- [Irreflexive Property](core-owl.~IrreflexiveProperty) — The class of irreflexive properties
- [Named Individual](core-owl.~NamedIndividual) — The class of named individuals
- [Negative Property Assertion](core-owl.~NegativePropertyAssertion) — The class of negative property assertions. A reification node declaring that \`(sourceIndividual, assertionProperty, targetIndividual\|targetValue)\` does NOT…
- [Nothing](core-owl.~Nothing) — The empty class
- [Object Property](core-owl.~ObjectProperty) — The class of object properties that relate individuals to individuals
- [Ontology](core-owl.~Ontology) — The class of ontologies
- [Reflexive Property](core-owl.~ReflexiveProperty) — The class of reflexive properties
- [Restriction](core-owl.~Restriction) — The class of property restrictions
- [Symmetric Property](core-owl.~SymmetricProperty) — The class of symmetric properties
- [Thing](core-owl.~Thing) — The class of all individuals
- [Transitive Property](core-owl.~TransitiveProperty) — The class of transitive properties

## Referenced by

### ← Domain

- [Complement Of](core-owl.complementOf) — The property for specifying class complements
- [Disjoint Union Of](core-owl.disjointUnionOf) — Declares the subject class as the disjoint union of the listed classes — i.e. equivalent to their \`unionOf\` AND every pair of listed classes is \`disjointWith\`.…
- [Disjoint With](core-owl.disjointWith) — The property for declaring two classes as disjoint
- [Distinct Members](core-owl.distinctMembers) — The property for declaring a list of pairwise different individuals
- [Equivalent Class](core-owl.equivalentClass) — The property for declaring two classes as equivalent
- [Has Key](core-owl.hasKey) — Declares that the listed properties (an \`rdf:List\` of ObjectProperty / DatatypeProperty values) jointly identify individuals of the subject class — i.e. two…
- [Intersection Of](core-owl.intersectionOf) — The property for defining a class as an intersection of other classes
- [One Of](core-owl.oneOf) — The property for defining a class by enumeration of its individuals
- [Union Of](core-owl.unionOf) — The property for defining a class as a union of other classes

### ← Range

- [All Values From](core-owl.allValuesFrom) — The property that determines the class that all values of a property must belong to
- [Complement Of](core-owl.complementOf) — The property for specifying class complements
- [Disjoint With](core-owl.disjointWith) — The property for declaring two classes as disjoint
- [Equivalent Class](core-owl.equivalentClass) — The property for declaring two classes as equivalent
- [On Class](core-owl.onClass) — The property that determines the class that a qualified restriction refers to
- [Some Values From](core-owl.someValuesFrom) — The property that determines the class that at least one value of a property must belong to

### ← Subclass Of

- [Deprecated Class](core-owl.~DeprecatedClass) — The class of deprecated classes
- [Restriction](core-owl.~Restriction) — The class of property restrictions

---

*Generated from kanonak.org/core-owl@2.4.0/Class. Edit the package, not this page.*
