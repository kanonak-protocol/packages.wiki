*Class*

# Field

One field of a Struct (or Variant). Embedded within its owner's wire.fields list; never a standalone declaration.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Class

- [StructShape](wire-form.~StructShape)

### ← Domain

- [Body Schema](wire-form.bodySchema) — The class whose generated (kanonak-codec) shape the JSON tail parses against. REQUIRED when encodedAs is JsonBody; forbidden otherwise.
- [Byte Length](wire-form.byteLength) — Exact byte count. REQUIRED when encodedAs is FixedBytes; forbidden otherwise.
- [Encoded As](wire-form.encodedAs) — The field's wire form: a Primitive member, or a declared Struct/Union (composition — the referenced declaration's layout is encoded in place).
- [Field Name](wire-form.fieldName) — The generated accessor's logical name (lowerCamelCase). Each language port renders it per idiom — the name, like everything else here, is authored once.

### ← Range

- [Fields](wire-form.fields) — The Struct's fields, IN BYTE ORDER — the list order is the wire layout. At most one tail-typed field (Rest, JsonBody), and only in final position.

### ← Target Class

- [FieldShape](wire-form.~FieldShape)

---

*Generated from kanonak.org/wire-form@1.2.0/Field. Edit the package, not this page.*
