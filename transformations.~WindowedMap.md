*Class*

# Windowed Map

Sliding-window iterator. For a sorted source \`\[s\_0, s\_1, …, s\_{n-1}\]\` of length n and \`windowSize: k\`, evaluates \`windowBody\` once for each \`i ∈ \[0, n-k\]\` with \`windowVar\` bound to the list \`\[s\_i, s\_{i+1}, …, s\_{i+k-1}\]\`. Stride is always 1 — every consecutive window is visited. If n \< k, no emissions (silent empty result; matches the over-empty-source behavior of every other iterator). The body accesses individual window positions via \`tx.ListItemAt\`. Use \`tx.PairwiseMap\` instead for the common windowSize-2 case — cleaner authoring with named first/second binders.

[Class](core-rdf.~Class)

- **Subclass Of:** [List-Sourced Expression](transformations.~ListSourcedExpression)

## Referenced by

### ← Domain

- [Window Body](transformations.windowBody) — Per-window body. Evaluated once per window position with \`windowVar\` bound to the current window list. Use \`tx.ListItemAt\` to access individual positions.…
- [Window Size](transformations.windowSize) — Number of consecutive elements visible at each iteration. Required; must be a positive integer \>= 1. Authors typically use 2 (pairwise) or 3 (running-3 windows…
- [Window Var](transformations.windowVar) — Name of the variable bound to each window inside \`windowBody\`. The bound value is a list of exactly \`windowSize\` elements from the source, in source order.…

---

*Generated from kanonak.org/transformations@3.20.0/WindowedMap. Edit the package, not this page.*
