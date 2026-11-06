*Class*

# List-Sourced Expression

Abstract intermediate. Captures the "expression that consumes a list-yielding source" pattern. Not directly instantiable — authors instantiate one of the concrete subclasses below.

[Class](core-rdf.~Class)

- **Subclass Of:** [Expression](transformations.~Expression)

## Referenced by

### ← Domain

- [Source](transformations.source) — Expression that yields the list this list-sourced expression operates on. Typically a VarRef to \`inputs\`, a PropertyRead that returns a list-valued property,…

### ← Subclass Of

- [Iterating Expression](transformations.~IteratingExpression) — Abstract intermediate for expressions that bind each element of \`source\` to a loop variable and evaluate a per-element body. The body's shape and the way the…
- [Join](transformations.~Join) — Concatenates the string elements of \`source\` with \`separator\` between adjacent pairs. Distinct from Concat (which takes individually authored parts) — Join…
- [List Aggregate](transformations.~ListAggregate) — Abstract intermediate. Reductions that take a list and yield a scalar (cardinality, sum, min, max). Subclasses add no extra properties — the difference is in…
- [List Item At](transformations.~ListItemAt) — Returns the source list's element at the (0-based) \`itemIndex\`, or undefined if the index is out of bounds. Used to access individual positions of a…
- [Pairwise Map](transformations.~PairwiseMap) — Ergonomic shortcut for the dominant \`WindowedMap windowSize: 2\` case. For a source \`\[s\_0, s\_1, …, s\_{n-1}\]\`, evaluates \`pairBody\` once per consecutive pair…
- [Reverse](transformations.~Reverse) — Returns the source list with its elements reversed. Useful for rendering newest-first orderings, latest-snapshot-on-top indexes, etc., when the source is in…
- [Scan](transformations.~Scan) — Running-aggregation iterator. For a source \`\[s\_0, s\_1, …, s\_{n-1}\]\`, evaluates \`initialState\` once at scan start to seed the accumulator, then evaluates…
- [Windowed Map](transformations.~WindowedMap) — Sliding-window iterator. For a sorted source \`\[s\_0, s\_1, …, s\_{n-1}\]\` of length n and \`windowSize: k\`, evaluates \`windowBody\` once for each \`i ∈ \[0, n-k\]\` with…

---

*Generated from kanonak.org/transformations@3.20.0/ListSourcedExpression. Edit the package, not this page.*
