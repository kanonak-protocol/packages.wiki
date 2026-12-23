*Class*

# Variant

One arm of a Union: a Struct (ordered fields) plus the tagValue that selects it. Embedded within its Union's wire.variants list; never a standalone declaration.

[Class](core-rdf.~Class)

- **Subclass Of:** [Struct](wire-form.~Struct)

## Referenced by

### ← Class

- [UnionShape](wire-form.~UnionShape)

### ← Domain

- [Tag Value](wire-form.tagValue) — The discriminator value selecting this variant. Unique within the Union.
- [Variant Name](wire-form.variantName) — The generated variant's logical name (lowerCamelCase).

### ← Range

- [Variants](wire-form.variants) — The union's arms. tagValue decides dispatch; list order carries no wire meaning. tagValues MUST be unique within the Union and fit taggedBy's range.

### ← Target Class

- [VariantShape](wire-form.~VariantShape)

---

*Generated from kanonak.org/wire-form@1.2.0/Variant. Edit the package, not this page.*
