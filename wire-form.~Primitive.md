*Class*

# Primitive

The closed set of primitive field types. Byte semantics are defined by the kanonak-wire runtime kernel, wireFormatVersion "1" — big-endian integers, lowercase-canonical 16-byte UUIDs, strict (never lossy) UTF-8, fail-loud errors, zero-copy views. This enumeration grows only with a real consumer AND a kernel that already covers the addition (never ahead of the kernel).

[Class](core-rdf.~Class)

- **Subclass Of:** [Wire Form](wire-form.~WireForm)
- **One Of:** [U8](wire-form.~U8), [U16BE](wire-form.~U16BE), [U32BE](wire-form.~U32BE), [Fixed Bytes](wire-form.~FixedBytes), [UUID](wire-form.~Uuid), [Length-Prefixed UTF-8](wire-form.~LenPrefixedUtf8), [Rest](wire-form.~Rest), [JSON Body](wire-form.~JsonBody)

## Instances (8)

- [Fixed Bytes](wire-form.~FixedBytes) — Exactly byteLength raw bytes (the Field MUST carry wire.byteLength). Decoded as a zero-copy view where the language has one.
- [JSON Body](wire-form.~JsonBody) — All remaining bytes decoded as strict UTF-8 and parsed as JSON against the Field's wire.bodySchema class. A tail type: legal only as the FINAL field. Never…
- [Length-Prefixed UTF-8](wire-form.~LenPrefixedUtf8) — A u16be byte length, then exactly that many bytes decoded as strict UTF-8. Unlike the tail types this may appear at any position. Added for a real consumer: a…
- [Rest](wire-form.~Rest) — All remaining bytes (possibly zero), as a zero-copy view. A tail type: legal only as the FINAL field of its Struct or Variant.
- [U16BE](wire-form.~U16BE) — Two bytes, big-endian, unsigned, 0..65535.
- [U32BE](wire-form.~U32BE) — Four bytes, big-endian, unsigned, 0..2^32-1. Languages without a fitting unsigned type widen (e.g. Java long) — exactness above 2^31 is normative.
- [U8](wire-form.~U8) — One byte, unsigned, 0..255.
- [UUID](wire-form.~Uuid) — Exactly 16 bytes. String form is lowercase hyphenated 8-4-4-4-12; any 16 bytes are legal (no version/variant validation).

## Referenced by

### ← Class

- [ConstantGroupShape](wire-form.~ConstantGroupShape)
- [UnionShape](wire-form.~UnionShape)

### ← Range

- [Members Encoded As](wire-form.membersEncodedAs) — The wire type of every member. Version 1 permits U8, U16BE, or U32BE.
- [Tagged By](wire-form.taggedBy) — The discriminator primitive read before the variant body. Version 1 permits U8 only (widen only with a real consumer).

---

*Generated from kanonak.org/wire-form@1.2.0/Primitive. Edit the package, not this page.*
