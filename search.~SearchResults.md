*Class*

# Search Results

The outcome of a search over a Kanonak catalog: the query, the scope it ran against, and an ordered list of scored matches. Constructed at query time by a search-capable origin (e.g. an opt-in \`kanonak serve --search\`) and rendered through the look system like any other resource — it is not persisted data with a stable URI. Modeling results as a resource means the UI renders them with the same machinery as everything else: each match's own card plus its similarity, declaratively.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Domain

- [Query](search.query) — The keyword(s) the user searched for.
- [Results](search.results) — The matches, ordered by score descending. Each entry is an embedded SearchResult; list order is the canonical ranking.
- [Scope](search.scope) — The level the search ran against, matching the URL hierarchy the query was issued at — the publisher, a package, or a single resource. Absent means the whole…

---

*Generated from kanonak.org/search@1.2.0/SearchResults. Edit the package, not this page.*
