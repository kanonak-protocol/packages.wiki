# core-rdf

- [Alt](core-rdf.~Alt) — The class of containers of alternatives — a set of resources from which one is selected, typically based on application criteria. Mirrors \`rdf:Alt\`.
- [Bag](core-rdf.~Bag) — The class of unordered containers — a collection of resources whose membership is significant but order is not. Mirrors \`rdf:Bag\`.
- [Class](core-rdf.~Class) — The class of classes
- [Comment](core-rdf.comment) — A description of the subject resource
- [Container](core-rdf.~Container) — The class of RDF containers — Bag, Seq, and Alt. Containers are RDF resources whose members are reachable via \`rdf:\_1\`, \`rdf:\_2\`, ... (instances of…
- [Container Membership Property](core-rdf.~ContainerMembershipProperty) — The class of properties (e.g. \`rdf:\_1\`) that relate a container to one of its members. Every instance of this class has \`rdfs:member\` as a super-property.…
- [Datatype](core-rdf.~Datatype) — The class of RDF datatypes
- [Domain](core-rdf.domain) — A domain of a property
- [First](core-rdf.first) — The first item in the subject RDF list
- [HTML](core-rdf.~HTML) — The datatype of HTML literals — string lexical values that conform to the HTML5 fragment serialization. Mirrors \`rdf:HTML\`.
- [Is Defined By](core-rdf.isDefinedBy) — Indicates a resource (typically an ontology document) defining the subject resource. A more precise statement than \`seeAlso\`: the target is the authoritative…
- [Label](core-rdf.label) — A human-readable name for the subject
- [Lang String](core-rdf.langString) — The datatype of language-tagged strings. Every plain literal that carries a language tag (e.g. \`"hello"@en\`) has this datatype. Mirrors \`rdf:langString\`.
- [List](core-rdf.~List) — The class of RDF Lists
- [Literal](core-rdf.~Literal) — The class of literal values, e.g. textual strings and integers
- [Member](core-rdf.member) — A member of the subject container. The most general membership property — every container-membership property (e.g. rdf:\_1, rdf:\_2, ...) is a \`subPropertyOf\`…
- [Nil](core-rdf.nil) — The empty list, with no items in it
- [Object](core-rdf.object) — The object of the reified statement. May be either a Resource or a Literal — \`rdfs:Resource\` is the most general type that covers both. Mirrors \`rdf:object\`.
- [Plain Literal](core-rdf.~PlainLiteral) — The datatype of plain literals (with or without a language tag). Retained for compatibility with RDF 1.0 / OWL 2 RDF-Based Semantics; in RDF 1.1, plain…
- [Predicate](core-rdf.predicate) — The predicate of the reified statement. Mirrors \`rdf:predicate\`.
- [Property](core-rdf.~Property) — The class of RDF properties
- [Range](core-rdf.range) — A range of a property
- [Resource](core-rdf.~Resource) — The class resource, everything
- [Rest](core-rdf.rest) — The rest of the subject RDF list after the first item
- [See Also](core-rdf.seeAlso) — Indicates a resource that might provide additional information about the subject resource. Annotation only — implies no formal relationship. Mirrors…
- [Seq](core-rdf.~Seq) — The class of ordered containers — a sequence of resources where member order is significant. Mirrors \`rdf:Seq\`.
- [Statement](core-rdf.~Statement) — The class of reified RDF statements. An instance describes a single triple — its subject, predicate, and object — so that further metadata (provenance,…
- [Subclass Of](core-rdf.subClassOf) — The subject is a subclass of a class
- [Subject](core-rdf.subject) — The subject of the reified statement. Mirrors \`rdf:subject\`.
- [Subproperty Of](core-rdf.subPropertyOf) — The subject is a subproperty of a property
- [Type](core-rdf.type) — States that a resource is an instance of a class
- [Value](core-rdf.value) — Idiomatic property used to identify the principal value (usually a string) of a property when the property value is a structured resource (e.g. a quantity with…
- [XML Literal](core-rdf.~XMLLiteral) — The datatype of XML literals — well-formed XML fragments. Mirrors \`rdf:XMLLiteral\`.

---

*Generated from kanonak.org/core-rdf@1.2.0. Edit the package, not this page.*
