*Class*

# Connector

An edge specification for a Sequence: \`relation\` (required) is the property that constitutes the message; \`lineStyle\` (optional) is how it draws when the ontology is silent. Structure is consulted first — a relation declared owl.SymmetricProperty draws undirected, and one that is the owl.inverseOf another connector draws as the reply leg — and \`lineStyle\` speaks only for what the graph cannot say.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Domain

- [Line Style](look.lineStyle) — The visual kind of the edge, shared across every diagram that draws edges so one vocabulary serves them all. Supported values: - \`solid\` — solid line,…
- [Relation](look.relation) — The property that constitutes an edge. On a Facet it is the property traversed from the page instance to the facet's nodes, e.g. \`protocols.hasConvention\`; on…

### ← Range

- [Connectors](look.connectors) — The ordered list of Connector specs naming which object properties count as messages. This is an overlay: the domain ontology declares nothing about sequences;…

---

*Generated from kanonak.org/look@2.6.0/Connector. Edit the package, not this page.*
