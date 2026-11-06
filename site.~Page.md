*Class*

# Page

Abstract — a publishable page. Carries the output path the site builder writes the materialized artifact to. Concrete subclasses are StaticPage (authored content), ResourcePage (a wrapper that publishes any other resource at a given path), and AggregateView (a page produced by aggregating across multiple resources).

[Class](core-rdf.~Class)

- **Subclass Of:** [Resource](core-rdf.~Resource)

## Referenced by

### ← Domain

- [Output Path](site.outputPath) — Relative path where the materialized artifact should be written by \`kanonak site build\`, e.g. \`about/index.html\` or \`snapshot@1.0.4/view.html\`. Resolved…

### ← Subclass Of

- [Aggregate View](site.~AggregateView) — A page produced by aggregating across multiple resources of one class — a timeline, an index, a diff page. Wraps a SetTransformation reference + scope…
- [Resource Page](site.~ResourcePage) — A page that publishes an existing resource (declared elsewhere) at a specific output path. Use when the resource itself is the page content but its publication…
- [Static Page](site.~StaticPage) — A page whose content is authored directly rather than derived from other resources. Examples: about, privacy, documentation landing. Carries a title plus a…

---

*Generated from kanonak.org/site@1.2.0/Page. Edit the package, not this page.*
