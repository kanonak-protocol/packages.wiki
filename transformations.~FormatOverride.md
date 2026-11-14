*Class*

# Format Override

Per-output-format adjustments applied during serialization. Backends that accept overrides read these from the transformation at render time; backends that ignore them are unaffected.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Domain

- [Format Target](transformations.formatTarget) — The OutputFormat this override applies to.
- [Metadata Keys](transformations.metadataKeys) — Optional include-list of metadata entry keys to emit, in order. Keys outside this list are skipped. Multi-valued; if absent, the backend emits all metadata…
- [Metadata Renames](transformations.metadataRenames) — AST-key → emitted-key renames. Multi-valued.
- [Omit Wrapper](transformations.omitWrapper) — When true, the backend suppresses its default chrome — e.g. the HTML backend's \`\<!DOCTYPE html\>...\<style\>...\</style\>...\</html\>\` shell and the \`\<dl…
- [Trailing Newline](transformations.trailingNewline) — Whether to append a final newline to the serialized output.

### ← Range

- [Format Overrides](transformations.formatOverrides) — Per-format adjustments (metadata key filtering, key renames, trailing-newline policy) applied by the backend during serialization.

---

*Generated from kanonak.org/transformations@3.23.0/FormatOverride. Edit the package, not this page.*
