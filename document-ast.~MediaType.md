*Class*

# Media Type

A named IANA media type (MIME type). Used on RawBlock instances to tell backends how to interpret the raw content. Modeled as a named-instance vocabulary (rather than plain strings) so backend dispatch stays URI-equal rather than string-equal, consistent with the rest of the ontology.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Instances (7)

- [CSS](document-ast.text-css) — A stylesheet (Cascading Style Sheets) source. Used by the stylesheet backend to pass CSS through verbatim, and by HTML backends that wrap RawBlock(text/css) in…
- [HTML](document-ast.text-html) — An HTML fragment, already rendered. HTML backends emit it unescaped (trusted passthrough). Non-HTML backends typically fall back to escaped-text behavior or…
- [JSON](document-ast.application-json) — A JSON value (serialized as text). Backends may pretty-print or pass through depending on target format.
- [Markdown](document-ast.text-markdown) — CommonMark-flavored markdown. HTML backends run this content through a markdown renderer; Markdown backends emit it verbatim.
- [Plain Text](document-ast.text-plain) — Unformatted text. Backends should emit without interpretation (but with format-appropriate escaping, e.g., HTML entity encoding).
- [SVG](document-ast.image-svg-xml) — An SVG (Scalable Vector Graphics) fragment. Because SVG is valid inline HTML5, the HTML backend embeds it verbatim (trusted passthrough, same policy as…
- [YAML](document-ast.text-yaml) — A YAML document. Useful for embedding configuration snippets inside generated documentation.

## Referenced by

### ← Domain

- [MIME Type](document-ast.mimeType) — The canonical IANA MIME type string for this MediaType instance (e.g. "text/markdown", "text/html", "application/json"). Useful for interop with systems that…

### ← Range

- [Media Type](document-ast.mediaType) — The media type of the sibling \`rawContent\`. Backends dispatch on this URI: HTML backend runs \`text/markdown\` content through a markdown renderer, passes…

---

*Generated from kanonak.org/document-ast@1.5.0/MediaType. Edit the package, not this page.*
