*Class*

# Channel

A quantitative channel layered on a Facet's topology role: maps a numeric value read from each node onto a visual variable. Rides on the role — e.g. a connector edge's thickness or a node tile's opacity. v1 auto-scales linearly across the node set's observed \[min, max\]; an explicit scale domain/range can be added later. This is the open, general "channel" family — new domains add channels (numeric → visual variable), not new structural roles.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Domain

- [Map Path](look.mapPath) — A \`tx.Expression\` (same shape as metricPath) resolving to the numeric value on each node — e.g. a \`tx.Traverse\` through wv.confidence to est.estimateMean. The…
- [To](look.to) — The visual variable the scaled value maps to: "thickness" (connector edge stroke width) or "opacity" (node/edge alpha).

### ← Range

- [Channels](look.channels) — Optional quantitative channels layered on the facet's topology role.

---

*Generated from kanonak.org/look@2.6.0/Channel. Edit the package, not this page.*
