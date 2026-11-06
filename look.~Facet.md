*Class*

# Facet

One dimension of a Diagram. \`relation\` is the property traversed from the page instance to the facet's nodes; \`encode\` is the EncodingRole that determines how those nodes and the relationship are drawn.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Domain

- [Channels](look.channels) — Optional quantitative channels layered on the facet's topology role.
- [Edge Label](look.edgeLabel) — Static text drawn on each of the facet's edges (connector / DAG) to say WHAT the relationship is. Overrides \`labelEdges\`.
- [Edge Value](look.edgeValue) — Optional \`tx.Expression\` (same shape as metricPath) evaluated PER EDGE to a dynamic value shown on that edge (e.g. the actual weight on each "weighs on"…
- [Edges](look.edges) — Optional inter-node predicate for a \`connector\` facet. When present, the facet renders as a layered DAG: an edge is drawn for every statement \`nodeA \<edges\>…
- [Encode](look.encode) — The EncodingRole this facet maps its relationship to — \`look.cluster\`, \`look.connector\`, and so on.
- [Expand](look.expand) — Optional reference to a named Diagram that each node EXPANDS into as its own sub-diagram — recursion. The referenced Diagram may reference itself, giving…
- [Label Edges](look.labelEdges) — When true and no static \`edgeLabel\` is set, label each edge with the relationship predicate's own \`rdfs.label\` — ontology-driven edge labels.
- [Mark](look.mark) — Optional band rendered as each node's glyph in place of its identity tile — ANY look band (Distribution, TimePlot, StatRow, ...) computed against the node as…
- [Node Note](look.nodeNote) — Optional \`tx.Expression\` (same shape as metricPath) evaluated on each node to a value shown as small secondary text beside the node label (e.g. a weight or…
- [Node Tier](look.nodeTier) — Semantic-zoom tier each node tile renders at — "chip", "icon" (default), "card", or "full". Because a node tile is a responsive SemanticSvg, its rendered size…
- [Relation](look.relation) — The property that constitutes an edge. On a Facet it is the property traversed from the page instance to the facet's nodes, e.g. \`protocols.hasConvention\`; on…

### ← Range

- [Facets](look.facets) — The ordered list of Facets that compose the Diagram. Each is traversed from the page instance and rendered into the diagram SVG.

---

*Generated from kanonak.org/look@2.6.0/Facet. Edit the package, not this page.*
