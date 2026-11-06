*Class*

# Node Kind

The closed set of node kinds a nodeKind constraint can require. The three members mirror the W3C kinds and map onto the Kanonak value trichotomy: IRI is a reference to a named resource, BlankNode is an embedded (anonymous) resource, Literal is a datatype value. Mirrors sh:NodeKind.

[Class](core-rdf.~Class)

- **Subclass Of:** [Resource](core-rdf.~Resource)

## Instances (3)

- [Blank Node](core-shacl.~BlankNode) — The value must be an embedded (anonymous) resource — a node with no canonical URI of its own. Mirrors sh:BlankNode.
- [IRI](core-shacl.~IRI) — The value must be a reference to a named resource (in Kanonak terms, a reference resolving to a canonical URI). Mirrors sh:IRI.
- [Literal](core-shacl.~Literal) — The value must be a datatype value (string, number, boolean, date, ...). Mirrors sh:Literal.

## Referenced by

### ← Range

- [Node Kind](core-shacl.nodeKind) — The kind of node every value of the property must be — a reference, an embedded resource, or a literal. Coarser than datatype/class and orthogonal to both:…

---

*Generated from kanonak.org/core-shacl@1.8.0/NodeKind. Edit the package, not this page.*
