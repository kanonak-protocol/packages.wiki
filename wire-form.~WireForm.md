*Class*

# Wire Form

Anything a Field may be encoded as: a Primitive member, or a declared Struct or Union. Abstract — never instantiated directly.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Class

- [FieldShape](wire-form.~FieldShape)

### ← Range

- [Encoded As](wire-form.encodedAs) — The field's wire form: a Primitive member, or a declared Struct/Union (composition — the referenced declaration's layout is encoded in place).

### ← Subclass Of

- [Primitive](wire-form.~Primitive) — The closed set of primitive field types. Byte semantics are defined by the kanonak-wire runtime kernel, wireFormatVersion "1" — big-endian integers,…
- [Struct](wire-form.~Struct) — An ordered sequence of Fields encoded back-to-back with no padding, no alignment, and no in-band version byte (layout changes require a new package version).…
- [Union](wire-form.~Union) — A discriminated union: the tag (taggedBy's primitive) is read first, then exactly the matching Variant's fields. An unrecognized tag is a loud UnknownTag error…

---

*Generated from kanonak.org/wire-form@1.2.0/WireForm. Edit the package, not this page.*
