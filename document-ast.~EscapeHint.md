*Class*

# Escape Hint

Per-StructuredEntry policy that tells each format backend how to serialize the entry's value. Lives on StructuredEntry rather than on the StructuredScalar itself so that the same scalar type can be emitted differently in different output contexts. Exists because the two existing hardcoded transformers disagree on scalar escaping: SkillTransformer emits the skill \`description\` raw in YAML frontmatter, while AgentTransformer wraps the agent \`description\` in a YAML-safe double-quoted scalar. Both are valid for their case — the difference belongs to the transformation instance, not to the backend.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Instances (8)

- [DynamoDB Boolean](document-ast.esc-dynamodb-bool) — Emit as a DynamoDB \`BOOL\` attribute value. The hinted value must be a StringScalar holding exactly "true" or "false"; the backend emits \`{ "BOOL": true }\` / \`{…
- [DynamoDB Null](document-ast.esc-dynamodb-null) — Emit as a DynamoDB \`NULL\` attribute value. The hinted value is a StringScalar (its string content is ignored); the backend emits \`{ "NULL": true }\`.
- [DynamoDB Number](document-ast.esc-dynamodb-number) — Emit as a DynamoDB \`N\` attribute value. The hinted value must be a StringScalar holding a numeric literal; the backend emits \`{ "N": "\<value\>" }\` (DynamoDB…
- [JSON-encoded](document-ast.esc-json) — Emit as a JSON string literal. Produces a double-quoted, fully escaped value suitable for any JSON backend.
- [Raw](document-ast.esc-raw) — Emit the value verbatim, with no escaping. Unsafe if the value contains format-significant characters. Used today by SkillTransformer for the \`description\`…
- [TOML Multiline String](document-ast.esc-toml-multiline) — Emit as a TOML multiline basic string: triple-double-quoted, with embedded \`"""\` sequences escaped. Used today for the agent \`developer\_instructions\` TOML key,…
- [TOML Single-line String](document-ast.esc-toml-string) — Emit as a TOML basic string: double-quoted with backslash escaping for quotes, backslashes, and newlines. Used today for TOML keys like \`name\`, \`description\`,…
- [YAML-safe Scalar](document-ast.esc-yaml-safe) — Emit as a YAML scalar, double-quoting and escaping if the value contains any YAML flow indicators (colon, hash, brackets, quotes, etc.), or as a block literal…

## Referenced by

### ← Range

- [Escape Hint](document-ast.escapeHint) — Optional. Serialization hint consulted by backends when emitting a value. If omitted, the backend applies its default escaping for the value's type. As of…

---

*Generated from kanonak.org/document-ast@1.5.0/EscapeHint. Edit the package, not this page.*
