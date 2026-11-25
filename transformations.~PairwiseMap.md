*Class*

# Pairwise Map

Ergonomic shortcut for the dominant \`WindowedMap windowSize: 2\` case. For a source \`\[s\_0, s\_1, …, s\_{n-1}\]\`, evaluates \`pairBody\` once per consecutive pair with \`firstVar\` bound to s\_i and \`secondVar\` bound to s\_{i+1}. Emits n - 1 results in source order. Source of length 0 or 1 emits nothing (silent empty, matches WindowedMap). The canonical use case is rendering pairwise diffs between consecutive items in a sorted sequence — changelogs, audit- trail diffs, time-series deltas, schedule gap rendering, state-transition rendering. Body composes with the existing iterator family (Filter, Concat, etc.) for set-difference and other comparative computations.

[Class](core-rdf.~Class)

- **Subclass Of:** [List-Sourced Expression](transformations.~ListSourcedExpression)

## Referenced by

### ← Domain

- [First Var](transformations.firstVar) — Name of the variable bound to the first (earlier) element of each consecutive pair inside \`pairBody\`. Required.
- [Pair Body](transformations.pairBody) — Per-pair body. Evaluated once per consecutive pair with both \`firstVar\` and \`secondVar\` in scope. The result is collected in source order. Required. (Distinct…
- [Second Var](transformations.secondVar) — Name of the variable bound to the second (later) element of each consecutive pair inside \`pairBody\`. Required.

---

*Generated from kanonak.org/transformations@3.24.0/PairwiseMap. Edit the package, not this page.*
