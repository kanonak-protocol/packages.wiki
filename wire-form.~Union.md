*Class*

# Union

A discriminated union: the tag (taggedBy's primitive) is read first, then exactly the matching Variant's fields. An unrecognized tag is a loud UnknownTag error — never skipped, never defaulted.

[Class](core-rdf.~Class)

- **Subclass Of:** [Wire Form](wire-form.~WireForm), [Declaration](wire-form.~Declaration)

## Referenced by

### ← Domain

- [Tagged By](wire-form.taggedBy) — The discriminator primitive read before the variant body. Version 1 permits U8 only (widen only with a real consumer).
- [Variants](wire-form.variants) — The union's arms. tagValue decides dispatch; list order carries no wire meaning. tagValues MUST be unique within the Union and fit taggedBy's range.

### ← Target Class

- [UnionShape](wire-form.~UnionShape)

---

*Generated from kanonak.org/wire-form@1.2.0/Union. Edit the package, not this page.*
