*Class*

# Input Pattern

Subject selector. Picks instances of \`matchesClass\` that pass every \`requires\` predicate, and (for SetTransformation) optionally orders them by a list of SortKeys before binding \`inputs\`.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Domain

- [Matches Class](transformations.matchesClass) — The Class whose instances are eligible. The runner uses subclass-aware matching (RDFS rdfs9 semantics), so instances of any subclass of \`matchesClass\` qualify.
- [Requires](transformations.requires) — Properties that must each resolve to a non-empty value on a matching instance. Subjects missing any required property are silently skipped — they do not match.…
- [Sort By](transformations.sortBy) — Ordered list of sort criteria. The first SortKey is the primary sort; subsequent SortKeys break ties. No default sort — when sortBy is absent the runner binds…

### ← Range

- [Input Pattern](transformations.inputPattern) — Selector that picks which input subjects this Transformation operates on.

---

*Generated from kanonak.org/transformations@3.20.0/InputPattern. Edit the package, not this page.*
