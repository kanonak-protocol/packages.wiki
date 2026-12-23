*Class*

# Structured Map

An ordered key-value collection. Entry order is significant and is preserved from the author's specification through to the output file. Backends that produce key-value formats (YAML frontmatter, TOML, JSON) walk \`entries\` in order.

[Class](core-rdf.~Class)

- **Subclass Of:** [Structured Value](document-ast.~StructuredValue)

## Referenced by

### ← AST Class

- [any-resource-renderer](universal-derivations.any-resource-renderer)
- [as-attribute-value](universal-derivations.as-attribute-value)
- [resource-to-attribute-value](universal-derivations.resource-to-attribute-value)

### ← Domain

- [Entries](document-ast.entries) — The ordered list of key-value pairs inside a StructuredMap. Order is significant and preserved through serialization.

### ← Range

- [Metadata](document-ast.metadata) — The document's structured metadata channel. Backends that support key-value output (YAML frontmatter, TOML, JSON) serialize this channel. Narrative-only…

---

*Generated from kanonak.org/document-ast@1.5.0/StructuredMap. Edit the package, not this page.*
