*Class*

# Raw Block

A block of pre-formatted content in a declared media type. Borrowed from Pandoc's AST. Use for content that is already in a specific format (e.g., a markdown-formatted section body, a JSON snippet, an HTML fragment) and should be either parsed natively by backends that understand the format, or passed through verbatim by those that don't. This is how the transformation system expresses "this string is markdown, not plain text". A Markdown backend emits the \`rawContent\` verbatim because the content is already markdown; an HTML backend dispatches on \`mediaType\` and runs text/markdown content through its own markdown renderer before emitting HTML; a JSON backend serializes the RawBlock as a structured object with both channels. Pandoc's \`RawBlock(format, content)\` is the direct analogue.

[Class](core-rdf.~Class)

- **Subclass Of:** [Block](document-ast.~Block)

## Referenced by

### ← AST Class

- [any-resource-stylesheet](universal-derivations.any-resource-stylesheet) — The stylesheet of a resource whose class declares no look, styling what any-resource-renderer emits: links, badges and property lists. Its rules for the look's…
- [any-resource-svg](universal-derivations.any-resource-svg)

### ← Domain

- [Media Type](document-ast.mediaType) — The media type of the sibling \`rawContent\`. Backends dispatch on this URI: HTML backend runs \`text/markdown\` content through a markdown renderer, passes…
- [Raw Content](document-ast.rawContent) — The raw, pre-formatted content string of a RawBlock. Interpreted by backends according to the sibling \`mediaType\` property.

---

*Generated from kanonak.org/document-ast@1.5.0/RawBlock. Edit the package, not this page.*
