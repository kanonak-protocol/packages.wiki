*Class*

# Constant Group

A named registry of wire constants (channel ids, frame kinds, op codes) — generated as typed constants in every language, so cross-boundary numbers are never magic literals in any implementation.

[Class](core-rdf.~Class)

- **Subclass Of:** [Declaration](wire-form.~Declaration)

## Referenced by

### ← Domain

- [Constants](wire-form.constants) — The group's members. constantNames MUST be unique within the group.
- [Members Encoded As](wire-form.membersEncodedAs) — The wire type of every member. Version 1 permits U8, U16BE, or U32BE.

### ← Target Class

- [ConstantGroupShape](wire-form.~ConstantGroupShape)

---

*Generated from kanonak.org/wire-form@1.2.0/ConstantGroup. Edit the package, not this page.*
