*Class*

# Escape-Hintable

Abstract marker class for AST nodes that may carry an \`escapeHint\` (added in 1.3.0). Two things are EscapeHintable: a StructuredEntry (the hint applies to the entry's value, the original 1.0.0 placement) and a StructuredValue (the hint travels with the value itself — needed for scalars that sit inside a StructuredList, where there is no entry to hold it). Modeled as a shared superclass rather than a multi-valued \`escapeHint\` domain because the protocol's domain checking is single-valued and resolves through the class hierarchy: one \`domain: EscapeHintable\` covers StructuredEntry and every StructuredValue subclass at once. When a hint is present in both places — on a StructuredEntry and on the StructuredValue it holds — the entry-level hint wins. It is the more specific, closer-to-the-author placement.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Domain

- [Escape Hint](document-ast.escapeHint) — Optional. Serialization hint consulted by backends when emitting a value. If omitted, the backend applies its default escaping for the value's type. As of…

### ← Subclass Of

- [Structured Entry](document-ast.~StructuredEntry) — One key-value pair inside a StructuredMap. The optional \`escapeHint\` property tells each backend how to serialize the value — raw, YAML-safe scalar, TOML…
- [Structured Value](document-ast.~StructuredValue) — Abstract marker class for key-value / list / scalar data. Subclassed by StructuredMap, StructuredList, StringScalar, and IntegerScalar. Used for…

---

*Generated from kanonak.org/document-ast@1.5.0/EscapeHintable. Edit the package, not this page.*
