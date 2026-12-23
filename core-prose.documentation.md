*Datatype Property*

# Documentation

Long-form prose describing a resource. The Markdown counterpart of rdfs.comment: where comment is a short, plain one-liner, documentation is rich CommonMark that can embed \[<!-- -->\[reference\]\] links to specific resources (resolved through the document's import closure and validated like any reference). No domain is asserted - like rdfs.comment it applies to any resource. Rendered as a prose section by the look layer (self-suppressing when absent), so a package can describe its purpose and how its resources fit together, a class can document itself, and so on.

[Datatype Property](core-owl.~DatatypeProperty)

- **Range:** [Markdown](core-prose.~Markdown)

## Referenced by

### ← Skip

- [Protocol](protocols.~Protocol) — A protocol - a named set of conventions governing how a system is used or implemented

### ← Source

- [Kanonak Protocol](kanonak-org.home) — An open protocol for defining, versioning, and sharing semantic ontologies across distributed publishers.
- [Package](core-kanonak.~Package) — A Kanonak package with version and dependencies
- [Person](provenance.~Person) — A human credited with authoring or contributing to a resource. A Person's display name uses the conventional rdfs.label, with an optional rdfs.comment for a…
- [Protocol](protocols.~Protocol) — A protocol - a named set of conventions governing how a system is used or implemented
- [Resource](core-rdf.~Resource) — The class resource, everything

---

*Generated from kanonak.org/core-prose@1.4.0/documentation. Edit the package, not this page.*
