*Class*

# Property List

A block-level definition-list: an ordered sequence of (key, value) rows where each value can mix inline content (text, ResourceLinks) and nested blocks (recursive PropertyLists for embedded resources, future Tables). HTML backends emit \`\<dl\>\` with \`\<dt\>\` / \`\<dd\>\`. Markdown backends emit bolded key with indented value. The natural rendering for "this resource has these properties" — what the universal renderer produces for any resource by walking its statements.

[Class](core-rdf.~Class)

- **Subclass Of:** [Block](document-ast.~Block)

## Referenced by

### ← AST Class

- [any-resource-renderer](universal-derivations.any-resource-renderer)
- [render-value](universal-derivations.render-value)

### ← Domain

- [Property Entries](document-ast.propertyEntries) — The ordered list of (key, value) rows in this PropertyList. Order is significant and preserved through serialization.

---

*Generated from kanonak.org/document-ast@1.5.0/PropertyList. Edit the package, not this page.*
