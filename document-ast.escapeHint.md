*Object Property*

# Escape Hint

Optional. Serialization hint consulted by backends when emitting a value. If omitted, the backend applies its default escaping for the value's type. As of 1.3.0 the domain is EscapeHintable, so a hint may sit on a StructuredEntry (covers a scalar held under a map key) or on a StructuredValue directly (covers a scalar inside a StructuredList, which has no entry of its own). When both are present the entry-level hint wins.

[Object Property](core-owl.~ObjectProperty)

- **Domain:** [Escape-Hintable](document-ast.~EscapeHintable)
- **Range:** [Escape Hint](document-ast.~EscapeHint)

## Referenced by

### ← Field

- [as-attribute-value](universal-derivations.as-attribute-value)

---

*Generated from kanonak.org/document-ast@1.5.0/escapeHint. Edit the package, not this page.*
