*Class*

# Stat Row

A strip of labeled stats read off the page instance. \`stats\` is a list of Stat specs; each resolves a \`statPath\` (a \`tx.Expression\` reaching into embeddeds and references) against the instance and renders it as a labeled cell. Stats whose path doesn't resolve are omitted. Ontology- neutral — the publisher supplies the labels and paths (e.g. μ, ±σ, and 95% CI bounds read from an embedded estimate).

[Class](core-rdf.~Class)

- **Subclass Of:** [Band](look.~Band)

## Referenced by

### ← Domain

- [Stats](look.stats) — Ordered list of Stat cells rendered by a StatRow.

---

*Generated from kanonak.org/look@2.6.0/StatRow. Edit the package, not this page.*
