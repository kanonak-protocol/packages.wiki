*Class*

# Document

Root of a document AST. Carries two parallel channels: \`metadata\` (structured key-value data, used by frontmatter/TOML/JSON backends) and \`children\` (a block list, used by narrative backends such as Markdown and HTML). A single Document can be serialized by any number of format backends — each backend reads whichever channels it supports and ignores the rest. This dual-channel shape is what lets one Transformation produce both markdown-with-frontmatter and flat TOML from the same input.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Domain

- [Children](document-ast.children) — The document's narrative block list, in render order. Backends that support narrative content (Markdown, HTML, plain-text) walk this channel. Structured-only…
- [Metadata](document-ast.metadata) — The document's structured metadata channel. Backends that support key-value output (YAML frontmatter, TOML, JSON) serialize this channel. Narrative-only…

---

*Generated from kanonak.org/document-ast@1.5.0/Document. Edit the package, not this page.*
