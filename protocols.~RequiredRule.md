*Class*

# Required Rule

A rule that MUST be followed

[Class](core-rdf.~Class)

- **Subclass Of:** [Rule](protocols.~Rule)

## Instances (9)

- [EmptyStructsAreVariantsOnly](wire-form.~EmptyStructsAreVariantsOnly) — A Variant MAY declare zero fields (a tag-only message). A standalone Struct declaration MUST declare at least one field.
- [FieldOrderIsByteOrder](wire-form.~FieldOrderIsByteOrder) — The wire.fields list order IS the byte layout. Implementations MUST encode and decode fields in list order with no padding, alignment, or reordering.
- [FixedBytesRequiresLength](wire-form.~FixedBytesRequiresLength) — A field typed FixedBytes MUST carry wire.byteLength; any other field type MUST NOT.
- [GenerateDontInterpret](wire-form.~GenerateDontInterpret) — Wire declarations MUST be realized as generated static codecs; implementations MUST NOT interpret declarations on the per-frame data path.
- [JsonBodyRequiresSchema](wire-form.~JsonBodyRequiresSchema) — A field typed JsonBody MUST carry wire.bodySchema; any other field type MUST NOT.
- [KernelSemantics](wire-form.~KernelSemantics) — Primitive semantics are defined by the kanonak-wire runtime kernel at wireFormatVersion "1" (big-endian, strict UTF-8, lowercase UUID canonical form, fail-loud…
- [LayoutVersioning](wire-form.~LayoutVersioning) — Wire messages carry no in-band version. Any change to a Declaration's layout (fields, order, types, tags, constants) MUST ship as a new package version, never…
- [TagValuesUniqueAndInRange](wire-form.~TagValuesUniqueAndInRange) — Within a Union, every Variant's tagValue MUST be unique and MUST fit the taggedBy primitive's value range. Decoders MUST fail loudly (UnknownTag) on an…
- [TailTypesLast](wire-form.~TailTypesLast) — A field typed Rest or JsonBody MUST be the final field of its Struct or Variant, and at most one such field may appear.

## Referenced by

### ← Range

- [Has Required Rule](protocols.hasRequiredRule) — A required rule (MUST) that is part of this convention

---

*Generated from kanonak.org/protocols@2.3.0/RequiredRule. Edit the package, not this page.*
