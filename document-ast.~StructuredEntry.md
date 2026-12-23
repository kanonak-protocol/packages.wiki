*Class*

# Structured Entry

One key-value pair inside a StructuredMap. The optional \`escapeHint\` property tells each backend how to serialize the value — raw, YAML-safe scalar, TOML single-line string, TOML multiline string, or JSON-encoded. StructuredEntry is NOT a StructuredValue (it is not itself a value — it holds one); as of 1.3.0 both share the EscapeHintable marker so either can carry a hint.

[Class](core-rdf.~Class)

- **Subclass Of:** [Escape-Hintable](document-ast.~EscapeHintable)

## Referenced by

### ← AST Class

- [any-resource-renderer](universal-derivations.any-resource-renderer)
- [as-attribute-value](universal-derivations.as-attribute-value)
- [resource-to-attribute-value](universal-derivations.resource-to-attribute-value)

### ← Domain

- [Escape Hint](document-ast.escapeHint) — Optional. Per-entry serialization hint consulted by backends when emitting the value. If omitted, the backend applies its default escaping for the value's…
- [Key](document-ast.key) — The string key of a StructuredEntry.
- [Value](document-ast.value) — The value of a StructuredEntry. May be a scalar, list, or nested map.

### ← Range

- [Entries](document-ast.entries) — The ordered list of key-value pairs inside a StructuredMap. Order is significant and preserved through serialization.

---

*Generated from kanonak.org/document-ast@1.5.0/StructuredEntry. Edit the package, not this page.*
