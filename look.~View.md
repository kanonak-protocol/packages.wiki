*Class*

# View

Abstract base for the four look view types — ResourceView, PackageView, PublisherView, SemanticSvg. A look view is the VISUAL specialization of \[<!-- -->\[view.View\]\]: where a data View projects values through \`view.projections\`, a look view renders an ordered list of \[<!-- -->\[bands\]\] (its visual analog of projections) plus optional InstanceVariant rules. It binds to its context class the same way every View does — here CONTEXTUALLY, via the \`derivation.look\` attachment on a class, package, or publisher, so \`view.bind\` is supplied by the attachment and need not be authored. A look view carries no \`view.produces\` (it renders the bound instance rather than reshaping it into a new output class); \`projections\` / \`where\` are inherited but unused by the band surface.

[Class](core-rdf.~Class)

- **Subclass Of:** [View](view.~View)

## Referenced by

### ← Domain

- [Bands](look.bands) — Ordered list of bands that compose this view. Render order matches list order.
- [Variants](look.variants) — Optional list of conditional overrides. Each variant's WhenCondition is evaluated against the input instance; matching variants layer their token / look…

### ← Subclass Of

- [Package View](look.~PackageView) — The content of a package page (\`/{package}\` or \`/{package}/{version}\`). Bound to a Package resource via \`derivation.look\`. Aggregation bands (ResourceGrid,…
- [Publisher View](look.~PublisherView) — The content of the publisher root URL (\`/\`). Set as the \`rootView\` slot of a PublisherKit.
- [Resource View](look.~ResourceView) — The content of a resource page. Bound to a class via \`derivation.look\`; every instance of the class renders its resource URL through this view.
- [Semantic SVG](look.~SemanticSvg) — A single responsive SVG with four nested visibility tiers — tier-chip (rendered at \<60px wide), tier-icon (60-160), tier-card (160-400), and tier-full (\>=400).…

---

*Generated from kanonak.org/look@2.6.0/View. Edit the package, not this page.*
