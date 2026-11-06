*Class*

# Declaration

Marker superclass for the wire artifacts a package author declares — Structs, Unions, and ConstantGroups. Generators detect a package's wire surface as its subjects whose type is a subclass of Declaration, and emit static codecs/constants for exactly those. The declaration's subject name is the generated type's name.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Subclass Of

- [Constant Group](wire-form.~ConstantGroup) — A named registry of wire constants (channel ids, frame kinds, op codes) — generated as typed constants in every language, so cross-boundary numbers are never…
- [Struct](wire-form.~Struct) — An ordered sequence of Fields encoded back-to-back with no padding, no alignment, and no in-band version byte (layout changes require a new package version).…
- [Union](wire-form.~Union) — A discriminated union: the tag (taggedBy's primitive) is read first, then exactly the matching Variant's fields. An unrecognized tag is a loud UnknownTag error…

---

*Generated from kanonak.org/wire-form@1.2.0/Declaration. Edit the package, not this page.*
