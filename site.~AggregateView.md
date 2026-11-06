*Class*

# Aggregate View

A page produced by aggregating across multiple resources of one class — a timeline, an index, a diff page. Wraps a SetTransformation reference + scope discovery rules + output path. Materialized by the \`kanonak site build\` CLI command (one artifact per AggregateView instance, written to the declared outputPath).

[Class](core-rdf.~Class)

- **Subclass Of:** [Page](site.~Page)

## Referenced by

### ← Domain

- [Scope Class](site.scopeClass) — The class whose instances should be aggregated. Equivalent to a SetTransformation's inputPattern.matchesClass — the runner selects every instance of this class…
- [Scope Sources](site.scopeSources) — Package URIs whose instances participate in the aggregation. Each entry is a string of the form \`publisher/package\[@version\]\`. The literal string…
- [Transformation](site.transformation) — Reference to the SetTransformation that produces the aggregate artifact. The transformation's inputPattern.matchesClass should match scopeClass (or be an…

---

*Generated from kanonak.org/site@1.2.0/AggregateView. Edit the package, not this page.*
