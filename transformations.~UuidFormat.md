*Class*

# UUID Format

A text form a UUID is written in.

[Class](core-rdf.~Class)

- **One Of:** [Canonical UUID](transformations.canonical-uuid), [Hex UUID](transformations.hex-uuid)

## Instances (2)

- [Canonical UUID](transformations.canonical-uuid) — The 36-character canonical text: 32 lower-case hex digits in groups of 8, 4, 4, 4 and 12, joined by hyphens (RFC 9562, section 4).
- [Hex UUID](transformations.hex-uuid) — The 32 lower-case hex digits alone, without hyphens, for a name that can't hold one, such as an identifier in code.

## Referenced by

### ← Range

- [UUID Format](transformations.uuidFormat) — The text form the result is written in. Optional: \`canonical-uuid\` where it's absent.

---

*Generated from kanonak.org/transformations@3.22.0/UuidFormat. Edit the package, not this page.*
