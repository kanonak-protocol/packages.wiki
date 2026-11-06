*Class*

# Inline

Abstract marker class for inline (intra-paragraph) content: runs of text, emphasis, links, and so on. Inline instances live inside Block.inlines slots. v1.0.0 only ships the Text subclass; Emphasis/Strong/InlineCode/Link/LineBreak/SoftBreak follow.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Range

- [Inlines](document-ast.inlines) — The ordered inline content of a block (Heading, Paragraph).

### ← Subclass Of

- [Badge](document-ast.~Badge) — A small styled annotation rendered next to its surrounding inline content — the natural shape for "this resource is of type X" tags next to a heading, status…
- [Resource Link](document-ast.~ResourceLink) — A clickable link to another Kanonak resource. \`target\` carries the resource being linked to (an ObjectProperty value at the transformation level resolves to a…
- [Text](document-ast.~Text) — A run of plain text. Carries no formatting of its own. Backends may apply format-specific escaping (HTML entity encoding, etc.) when serializing.

---

*Generated from kanonak.org/document-ast@1.5.0/Inline. Edit the package, not this page.*
