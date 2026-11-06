*Object Property*

# Media Type

The media type of the sibling \`rawContent\`. Backends dispatch on this URI: HTML backend runs \`text/markdown\` content through a markdown renderer, passes \`text/html\` through verbatim (trusted), and falls back to \`\<pre\>\` escaping for unknown types.

[Object Property](core-owl.~ObjectProperty)

- **Domain:** [Raw Block](document-ast.~RawBlock)
- **Range:** [Media Type](document-ast.~MediaType)

---

*Generated from kanonak.org/document-ast@1.5.0/mediaType. Edit the package, not this page.*
