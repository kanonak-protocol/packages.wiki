*Class*

# Diagram

A relationship diagram derived from the page instance. Declares one or more \`facets\`, each traversing a relationship the class exposes and encoding it as a visual role. Nodes render as their own SemanticSvg identity tiles, composed into one content-sized SVG. Opt-in per class; place as many Diagram bands in a ResourceView as wanted, interleaved with prose, to compose a page like a rich article.

[Class](core-rdf.~Class)

- **Subclass Of:** [Band](look.~Band)

## Referenced by

### ← Domain

- [Facets](look.facets) — The ordered list of Facets that compose the Diagram. Each is traversed from the page instance and rendered into the diagram SVG.
- [Figure Title](look.figureTitle) — Optional caption shown with the diagram. Placed above the figure by default, or below it when \`titlePosition\` is "bottom".
- [Title Position](look.titlePosition) — Where the \`figureTitle\` sits relative to the figure — "top" (default) or "bottom" (caption style).

### ← Range

- [Expand](look.expand) — Optional reference to a named Diagram that each node EXPANDS into as its own sub-diagram — recursion. The referenced Diagram may reference itself, giving…

---

*Generated from kanonak.org/look@2.6.0/Diagram. Edit the package, not this page.*
