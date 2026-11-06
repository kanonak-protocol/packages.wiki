*Class*

# Block

Abstract marker class for block-level content in a narrative document. Subclassed by Heading, Paragraph, and (in future revisions) CodeBlock, BulletList, Table, BlockQuote, HorizontalRule, RawBlock, etc. Block instances live in Document.children.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Domain

- [Inlines](document-ast.inlines) — The ordered inline content of a block (Heading, Paragraph).

### ← Range

- [Children](document-ast.children) — The document's narrative block list, in render order. Backends that support narrative content (Markdown, HTML, plain-text) walk this channel. Structured-only…

### ← Subclass Of

- [Heading](document-ast.~Heading) — A section heading, numbered by \`level\` (1 = H1, 2 = H2, ...). Contains inline content in \`inlines\`. In Markdown backends this becomes \`\# text\`, \`\#\# text\`, etc;…
- [Paragraph](document-ast.~Paragraph) — A block of flowing text. Contains inline content in \`inlines\`. Markdown backends emit the inlines as a line followed by a blank line; HTML backends wrap in…
- [Property List](document-ast.~PropertyList) — A block-level definition-list: an ordered sequence of (key, value) rows where each value can mix inline content (text, ResourceLinks) and nested blocks…
- [Raw Block](document-ast.~RawBlock) — A block of pre-formatted content in a declared media type. Borrowed from Pandoc's AST. Use for content that is already in a specific format (e.g., a…
- [Table](document-ast.~Table) — Tabular layout. \`tableColumnLabels\` is the ordered list of column header strings (the first label is conventionally an empty string when the leftmost column…

---

*Generated from kanonak.org/document-ast@1.5.0/Block. Edit the package, not this page.*
