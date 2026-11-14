*Class*

# Distinct By

Iterates \`source\`, evaluates \`distinctKey\` per element with \`loopVar\` bound, and keeps the FIRST element seen for each distinct key value. Returns the deduplicated list in original order. Use when source has redundant entries (e.g. the same thesis appearing across multiple snapshots) and you only need each one once.

[Class](core-rdf.~Class)

- **Subclass Of:** [Iterating Expression](transformations.~IteratingExpression)

## Referenced by

### ← Domain

- [Distinct Key](transformations.distinctKey) — Per-element key expression. Elements with equal key values are deduplicated.

---

*Generated from kanonak.org/transformations@3.23.0/DistinctBy. Edit the package, not this page.*
