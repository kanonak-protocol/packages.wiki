*Class*

# Search Result

One match: the resource that matched and how strongly it matched. Embedded within SearchResults.results, ordered by score descending.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Domain

- [Resource](search.resource) — The resource that matched. Range is rdfs.Resource, so a result can point at anything — a class, an instance, a package. The UI renders the match through its…
- [Score](search.score) — How strongly the resource matched the query — a similarity, typically a cosine similarity (higher is more similar; normalized embeddings give a value in…

### ← Range

- [Results](search.results) — The matches, ordered by score descending. Each entry is an embedded SearchResult; list order is the canonical ranking.

---

*Generated from kanonak.org/search@1.2.0/SearchResult. Edit the package, not this page.*
