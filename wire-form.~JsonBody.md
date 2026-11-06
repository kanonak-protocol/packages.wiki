*Primitive*

# JSON Body

All remaining bytes decoded as strict UTF-8 and parsed as JSON against the Field's wire.bodySchema class. A tail type: legal only as the FINAL field. Never lossy — invalid UTF-8 or JSON is a loud error, not a fallback.

[Primitive](wire-form.~Primitive)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← One Of

- [Primitive](wire-form.~Primitive) — The closed set of primitive field types. Byte semantics are defined by the kanonak-wire runtime kernel, wireFormatVersion "1" — big-endian integers,…

---

*Generated from kanonak.org/wire-form@1.2.0/JsonBody. Edit the package, not this page.*
