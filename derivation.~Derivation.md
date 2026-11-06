*Class*

# Derivation

A single binding declaring how an instance of a class is derived into an artifact of a specific format and variant via a named transformation. Carried in lists on rdfs.Class.derivations and optionally per-instance.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Domain

- [Format](derivation.format) — The target format produced by this derivation. References a canonical Format instance from \`kanonak.org/formats@1.0.0\` or a publisher extension thereof.
- [Transformation](derivation.transformation) — Pointer to the published transformation that produces the artifact. Resolves at lookup time via TransformationReference's publisher / package / version / name…
- [Variant](derivation.variant) — The named variant within the format. Defaults to \`default\` when omitted on a Derivation declaration. A class with one derivation per format need not specify…

### ← Range

- [Derivations](derivation.derivations) — The list of derivations available for instances of the class. Each entry binds a (format, variant) pair to a transformation. Class-hierarchy override merges by…

---

*Generated from kanonak.org/derivation@1.3.0/Derivation. Edit the package, not this page.*
