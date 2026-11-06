*Class*

# Variant

A named variant within a format. The same class may have multiple derivations producing the same format but optimized for different contexts (default for the canonical view, compact for cards, summary for previews, focus for one-thing-at-a-time, etc.). Extensible — publishers may define their own variants.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Instances (6)

- [Card](derivation.card) — A self-contained card representation suitable for grid layouts, feeds, and dashboards. Usually shows an icon / image, a title, and a small amount of metadata.
- [Compact](derivation.compact) — A reduced representation suitable for embedding in lists, cards, or aggregate views. Typically emits less detail than the default variant.
- [Default](derivation.default) — The canonical / primary derivation for a format. Used when a consumer requests a format without specifying a variant.
- [Focus](derivation.focus) — A single-thing-at-a-time representation, optimized for the case where the resource is the sole subject of the page — typically with chrome de-emphasized.
- [Print](derivation.print) — A representation optimized for print or PDF output. May expand collapsed sections, drop interactive elements, and apply a print stylesheet.
- [Summary](derivation.summary) — A short-form summary representation. Typically a single paragraph or a few key facts, suitable for previews and snippets.

## Referenced by

### ← Range

- [Variant](derivation.variant) — The named variant within the format. Defaults to \`default\` when omitted on a Derivation declaration. A class with one derivation per format need not specify…

---

*Generated from kanonak.org/derivation@1.3.0/Variant. Edit the package, not this page.*
