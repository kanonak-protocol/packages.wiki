*Class*

# Property Entry

One row in a PropertyList: a \`propertyKey\` (the row's label) and a \`propertyValue\` (the row's content, which is itself a list of Inline and/or Block nodes — letting one entry mix text, links, and nested structure freely).

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← AST Class

- [any-resource-renderer](universal-derivations.any-resource-renderer)
- [render-value](universal-derivations.render-value)

### ← Domain

- [Property Key](document-ast.propertyKey) — The string key (label) of a PropertyEntry. Rendered as \`\<dt\>\` in HTML, bold prefix in Markdown.
- [Property Tooltip](document-ast.propertyTooltip) — Optional hover-text for the property key — displayed on the \`\<dt\>\` in HTML backends. Conventionally populated by the universal renderer with the predicate's…
- [Property Value](document-ast.propertyValue) — The value of a PropertyEntry. List-valued — accepts a sequence of Inline nodes (Text, ResourceLink) and/or Block nodes (nested PropertyList, RawBlock, etc.).…

### ← Range

- [Property Entries](document-ast.propertyEntries) — The ordered list of (key, value) rows in this PropertyList. Order is significant and preserved through serialization.

---

*Generated from kanonak.org/document-ast@1.5.0/PropertyEntry. Edit the package, not this page.*
