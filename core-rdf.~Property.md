*Class*

# Property

The class of RDF properties

[Class](core-rdf.~Class)

- **Subclass Of:** [Resource](core-rdf.~Resource)

## Instances (57)

- [Alternative Path](core-shacl.alternativePath) — A path expression whose values are the union of the values of each path it lists, a property or another path expression, in any order. With inversePath it lets…
- [Class](core-shacl.class) — The class that each value of the property must be an instance of.
- [Closed](core-shacl.closed) — When true, nodes in the focus set may carry ONLY the properties named by this shape's PropertyShape paths (plus any in ignoredProperties) — an undeclared…
- [Comment](core-rdf.comment) — A description of the subject resource
- [Conforms](core-shacl.conforms) — True when the evaluated data scope satisfies every shape — equivalently, when the report carries no results at Violation severity. Mirrors sh:conforms.
- [Datatype](core-shacl.datatype) — The datatype that each value of the property must carry (e.g. xsd:string).
- [Disjoint](core-shacl.disjoint) — A property whose values on the focus node share none with the values the path reaches from it: each value in both is a violation. With a sequence path it keeps…
- [Domain](core-rdf.domain) — A domain of a property
- [Featured resources](kanonak-org.featuredResources) — Resources a publisher chooses to feature on its publisher view.
- [First](core-rdf.first) — The first item in the subject RDF list
- [Flags](core-shacl.flags) — Optional regular-expression flags applied to pattern (e.g. "i").
- [Focus Node](core-shacl.focusNode) — The node that failed the constraint. Mirrors sh:focusNode.
- [Has Value](core-shacl.hasValue) — A value the property must have: at least one of its values equals this one. Here the value is a named individual (an enumeration member, a registered entry),…
- [Ignored Properties](core-shacl.ignoredProperties) — Properties exempt from a closed shape, as an rdf:List — most commonly rdfs.type, which every typed node carries. Only meaningful alongside closed: true.…
- [In](core-shacl.in) — The closed set of permitted values for the property, as an rdf:List. Generated as a literal union type.
- [Inverse Path](core-shacl.inversePath) — A path expression that follows its path from object to subject: the values of { inversePath: hasChild } on a node are the nodes whose hasChild names it. Its…
- [Is Defined By](core-rdf.isDefinedBy) — Indicates a resource (typically an ontology document) defining the subject resource. A more precise statement than \`seeAlso\`: the target is the authoritative…
- [Label](core-rdf.label) — A human-readable name for the subject
- [Max Count](core-shacl.maxCount) — Maximum number of values for the property. maxCount = 1 makes the property single-valued; greater than 1 or unspecified means a list.
- [Max Exclusive](core-shacl.maxExclusive) — Exclusive upper bound for numeric values. A value equal to it is a violation.
- [Max Inclusive](core-shacl.maxInclusive) — Inclusive upper bound for numeric values.
- [Max Length](core-shacl.maxLength) — Maximum string length of each value.
- [Member](core-rdf.member) — A member of the subject container. The most general membership property — every container-membership property (e.g. rdf:\_1, rdf:\_2, ...) is a \`subPropertyOf\`…
- [Message](core-shacl.message) — Human-readable text used as the validation error when a constraint on this shape is violated. Emitted into generated validators.
- [Min Count](core-shacl.minCount) — Minimum number of values for the property. minCount \>= 1 makes the property required (generated as non-optional); 0 or unspecified means optional.
- [Min Exclusive](core-shacl.minExclusive) — Exclusive lower bound for numeric values. A value equal to it is a violation.
- [Min Inclusive](core-shacl.minInclusive) — Inclusive lower bound for numeric values.
- [Min Length](core-shacl.minLength) — Minimum string length of each value.
- [Node Kind](core-shacl.nodeKind) — The kind of node every value of the property must be — a reference, an embedded resource, or a literal. Coarser than datatype/class and orthogonal to both:…
- [Object](core-rdf.object) — The object of the reified statement. May be either a Resource or a Literal — \`rdfs:Resource\` is the most general type that covers both. Mirrors \`rdf:object\`.
- [Path](core-shacl.path) — The path whose values this PropertyShape constrains: a property, for the values of that predicate on the focus node; a path expression written inline, an…
- [Pattern](core-shacl.pattern) — A regular expression every value of the property must match.
- [Predicate](core-rdf.predicate) — The predicate of the reified statement. Mirrors \`rdf:predicate\`.
- [Property](core-shacl.property) — A PropertyShape that constrains one of the target class's properties.
- [Qualified Max Count](core-shacl.qualifiedMaxCount) — The most values of the property that may conform to the qualified value shape: qualifiedMaxCount 1 with a shape selecting on a region says at most one value…
- [Qualified Min Count](core-shacl.qualifiedMinCount) — The fewest values of the property that must conform to the qualified value shape. Requires qualifiedValueShape. Mirrors sh:qualifiedMinCount.
- [Qualified Value Shape](core-shacl.qualifiedValueShape) — A shape that each value of the property is checked against, so that qualifiedMinCount and qualifiedMaxCount can bound how many of the values conform to it.…
- [Range](core-rdf.range) — A range of a property
- [Rest](core-rdf.rest) — The rest of the subject RDF list after the first item
- [Result](core-shacl.result) — A ValidationResult carried by this report. One result per violated constraint per focus node. Mirrors sh:result.
- [Result Message](core-shacl.resultMessage) — Human-readable description of the finding — the PropertyShape's message when it declares one, else evaluator-generated text. Mirrors sh:resultMessage.
- [Result Path](core-shacl.resultPath) — The path whose values violated the constraint: the shape's sh:path, a property or a path expression written inline. Absent for node-level findings (e.g. a…
- [Result Severity](core-shacl.resultSeverity) — The severity of this finding — the source shape's declared severity, or Violation by default. Mirrors sh:resultSeverity.
- [See Also](core-rdf.seeAlso) — Indicates a resource that might provide additional information about the subject resource. Annotation only — implies no formal relationship. Mirrors…
- [Severity](core-shacl.severity) — The severity a violation of this shape carries in a validation report. Defaults to Violation when absent. Mirrors sh:severity.
- [Source Constraint Component](core-shacl.sourceConstraintComponent) — WHICH kind of constraint failed, as a reference to a ConstraintComponent member — the discriminant that makes a report operable without parsing messages.…
- [Source Shape](core-shacl.sourceShape) — The shape whose constraint produced this finding. Absent when no shape did: a key violation comes from a class's owl.hasKey. Mirrors sh:sourceShape.
- [Subclass Of](core-rdf.subClassOf) — The subject is a subclass of a class
- [Subject](core-rdf.subject) — The subject of the reified statement. Mirrors \`rdf:subject\`.
- [Subproperty Of](core-rdf.subPropertyOf) — The subject is a subproperty of a property
- [Target Class](core-shacl.targetClass) — The class that a NodeShape applies to.
- [Target Node](core-shacl.targetNode) — A specific node this shape applies to, named directly. The most precise target: the focus set is exactly the listed nodes, independent of their types. Mirrors…
- [Target Objects Of](core-shacl.targetObjectsOf) — The shape applies to every node that is the OBJECT of a statement whose predicate is the given property. The object-position counterpart of targetSubjectsOf.…
- [Target Subjects Of](core-shacl.targetSubjectsOf) — The shape applies to every node that is the SUBJECT of a statement whose predicate is the given property. Structural targeting: the focus set is gathered from…
- [Type](core-rdf.type) — States that a resource is an instance of a class
- [Value](core-shacl.value) — The offending value — the specific value that violated the constraint, when one exists (a minCount violation has none). For a key violation, the other instance…
- [Value](core-rdf.value) — Idiomatic property used to identify the principal value (usually a string) of a property when the property value is a structured resource (e.g. a quantity with…

## Referenced by

### ← Domain

- [Domain](core-rdf.domain) — A domain of a property
- [Equivalent Property](core-owl.equivalentProperty) — The property for declaring two properties as equivalent
- [Property Disjoint With](core-owl.propertyDisjointWith) — The property for declaring two properties as disjoint
- [Range](core-rdf.range) — A range of a property
- [Subproperty Of](core-rdf.subPropertyOf) — The subject is a subproperty of a property

### ← Featured resources

- [Kanonak Protocol](kanonak-org.home) — An open protocol for defining, versioning, and sharing semantic ontologies across distributed publishers.

### ← Range

- [Annotated Property](core-owl.annotatedProperty) — The predicate of the axiom being annotated. Mirrors \`owl:annotatedProperty\`.
- [As](view.as) — The output property this Projection's \`value\` is stored under on the View's \`produces\` instance — a real property reference, not a free-text column name, so…
- [Assertion Property](core-owl.assertionProperty) — The property whose assertion is being negated. Mirrors \`owl:assertionProperty\`.
- [By Property](transformations.byProperty) — Reference to the Property whose value is read off each input as the sort key.
- [Disjoint](core-shacl.disjoint) — A property whose values on the focus node share none with the values the path reaches from it: each value in both is a violation. With a sequence path it keeps…
- [Equivalent Property](core-owl.equivalentProperty) — The property for declaring two properties as equivalent
- [Field](transformations.field) — The docast Property being bound.
- [Label Source](transformations.labelSource)
- [On Property](core-owl.onProperty) — The property that determines the property that a restriction refers to
- [Partition By](transformations.partitionBy) — Optional. Reference to a Property used to partition the matched input set for fan-out. When set, the runner reads this property off each matching input, groups…
- [Path](core-shacl.path) — The property whose values this PropertyShape constrains. Scoped here to a single predicate (no SHACL path expressions).
- [Property Disjoint With](core-owl.propertyDisjointWith) — The property for declaring two properties as disjoint
- [Read Property](transformations.readProp)
- [Render Property](transformations.renderProp)
- [Requires](transformations.requires) — Properties that must each resolve to a non-empty value on a matching instance. Subjects missing any required property are silently skipped — they do not match.…
- [Result Path](core-shacl.resultPath) — The property whose values violated the constraint. Absent for node-level findings (e.g. a closed-shape violation reports the offending property itself as the…
- [Subproperty Of](core-rdf.subPropertyOf) — The subject is a subproperty of a property
- [Target Objects Of](core-shacl.targetObjectsOf) — The shape applies to every node that is the OBJECT of a statement whose predicate is the given property. The object-position counterpart of targetSubjectsOf.…
- [Target Subjects Of](core-shacl.targetSubjectsOf) — The shape applies to every node that is the SUBJECT of a statement whose predicate is the given property. Structural targeting: the focus set is gathered from…
- [Through](transformations.through)
- [Via Property](transformations.viaProperty) — The owl.TransitiveProperty whose transitive closure defines the ordering this comparison consults. Required.

### ← Subclass Of

- [Annotation Property](core-owl.~AnnotationProperty) — The class of annotation properties
- [Container Membership Property](core-rdf.~ContainerMembershipProperty) — The class of properties (e.g. \`rdf:\_1\`) that relate a container to one of its members. Every instance of this class has \`rdfs:member\` as a super-property.…
- [Datatype Property](core-owl.~DatatypeProperty) — The class of datatype properties that relate individuals to data values
- [Deprecated Property](core-owl.~DeprecatedProperty) — The class of deprecated properties
- [Functional Property](core-owl.~FunctionalProperty) — The class of properties that can have at most one value for each individual
- [Object Property](core-owl.~ObjectProperty) — The class of object properties that relate individuals to individuals

---

*Generated from kanonak.org/core-rdf@1.2.0/Property. Edit the package, not this page.*
