*Primitive*

# Length-Prefixed UTF-8

A u16be byte length, then exactly that many bytes decoded as strict UTF-8. Unlike the tail types this may appear at any position. Added for a real consumer: a file-transfer response that carries a length-prefixed content-type ahead of the payload bytes.

[Primitive](wire-form.~Primitive)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← One Of

- [Primitive](wire-form.~Primitive) — The closed set of primitive field types. Byte semantics are defined by the kanonak-wire runtime kernel, wireFormatVersion "1" — big-endian integers,…

---

*Generated from kanonak.org/wire-form@1.2.0/LenPrefixedUtf8. Edit the package, not this page.*
