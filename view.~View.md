*Class*

# View

Abstract base for the canonical "shape over a class" primitive of the protocol. A View binds to a context class and declares an ordered output over the bound instance — a list of \`projections\` (named value cells) for a data View, or an ordered band surface for a visual subclass — plus optional boolean \`where\` filters. Not directly instantiable: authors instantiate a concrete subclass. Two families share this base: a DATA View (e.g. a query View materialized into an EphemeralPackage) projects values through \`projections\`; a VISUAL View (\`look.View\` and its ResourceView / PackageView / PublisherView / SemanticSvg subclasses) renders ordered \`look.bands\` instead — bands are the visual analog of projections. Both bind to a context class the same way (explicit \`bind\`, or supplied by a \`derivation.look\` attachment), share the same object-model path validation, and compute through the kanonak.org/transformations Expression vocabulary rather than a parallel one — a View is a use of \`tx.Expression\`, not a new function language.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Domain

- [Bind](view.bind) — The context class this View is a shape over — the type of the instance each Projection (or, for a visual subclass, each Band) is computed against. A reference…
- [Produces](view.produces) — The output class each result instance is typed as — the design-time schema of this View's result. Optional. When present, the View is a RESHAPING view: a…
- [Projections](view.projections) — Ordered list of Projections that map the input shape onto the \`produces\` output class. List order is significant — it is the order cells appear in the…
- [Where](view.where) — Optional list of boolean filter predicates. Each is a \`tx.Expression\` yielding a boolean (typically a \`tx.Equals\` / \`tx.GreaterThan\` / \`tx.Contains\` over a…

### ← Range

- [Root View](view.rootView) — The single root View this package publishes. Exactly one per ViewPackage: the package is the unit of versioning and addressing for that one View. Supporting…

### ← Subclass Of

- [View](look.~View) — Abstract base for the four look view types — ResourceView, PackageView, PublisherView, SemanticSvg. A look view is the VISUAL specialization of \[<!-- -->\[view.View\]\]:…

---

*Generated from kanonak.org/view@1.3.0/View. Edit the package, not this page.*
