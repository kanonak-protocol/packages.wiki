*Class*

# Struct

An ordered sequence of Fields encoded back-to-back with no padding, no alignment, and no in-band version byte (layout changes require a new package version). FIELD ORDER IS BYTE ORDER — the fields list is normative, not documentation.

[Class](core-rdf.~Class)

- **Subclass Of:** [Wire Form](wire-form.~WireForm), [Declaration](wire-form.~Declaration)

## Referenced by

### ← Domain

- [Fields](wire-form.fields) — The Struct's fields, IN BYTE ORDER — the list order is the wire layout. At most one tail-typed field (Rest, JsonBody), and only in final position.

### ← Subclass Of

- [Variant](wire-form.~Variant) — One arm of a Union: a Struct (ordered fields) plus the tagValue that selects it. Embedded within its Union's wire.variants list; never a standalone declaration.

### ← Target Class

- [StructShape](wire-form.~StructShape)

---

*Generated from kanonak.org/wire-form@1.2.0/Struct. Edit the package, not this page.*
