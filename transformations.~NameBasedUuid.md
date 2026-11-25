*Class*

# Name-Based UUID

Yields the RFC 9562 version 5 UUID of a name under a namespace: SHA-1 over the namespace UUID's 16 bytes followed by the UTF-8 bytes of the name, with the version and variant bits set (RFC 9562, section 5.5). The same namespace and name always give the same UUID, in every evaluator, so an identifier derived from a declaration, such as the UUID of its versionless URI, is stated in the declaration rather than computed in each consumer's code. The result is lower-case text, in the form \`uuidFormat\` names. A namespace that isn't a UUID in canonical text, or a name that isn't a string, is an evaluation error naming what was found, never a value.

[Class](core-rdf.~Class)

- **Subclass Of:** [Expression](transformations.~Expression)

## Referenced by

### ← Domain

- [UUID Format](transformations.uuidFormat) — The text form the result is written in. Optional: \`canonical-uuid\` where it's absent.
- [UUID Name](transformations.uuidName) — Expression yielding the name, a string, hashed as its UTF-8 bytes. Required.
- [UUID Namespace](transformations.uuidNamespace) — Expression yielding the namespace: a UUID in canonical text, 32 hex digits in groups of 8, 4, 4, 4 and 12 joined by hyphens, in either case (RFC 9562, section…

---

*Generated from kanonak.org/transformations@3.24.0/NameBasedUuid. Edit the package, not this page.*
