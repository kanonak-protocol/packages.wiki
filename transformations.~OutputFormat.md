*Class*

# Output Format

A target serialization format. Each named instance carries a \`backendUri\` that the runner uses as a registry key to find the IDocumentAstBackend that knows how to serialize a docast.Document to that format's bytes.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Instances (9)

- [DynamoDB JSON](transformations.dynamodb-json) — DynamoDB attribute-value JSON serialization. The backend walks docast.Document.metadata (the StructuredMap channel) and emits the \`{ "S": … } / { "N": … } / {…
- [HTML](transformations.html) — HTML serialization. Backend wraps RawBlock content directly.
- [JSON](transformations.json) — JSON serialization.
- [Markdown (with frontmatter)](transformations.markdown-with-frontmatter) — Markdown body preceded by a YAML or TOML frontmatter block.
- [Plain Markdown](transformations.plain-markdown) — Markdown body only — no frontmatter, no metadata block.
- [Stylesheet](transformations.stylesheet) — CSS stylesheet output. The backend walks docast.Document.children for the first RawBlock with mediaType=text/css and emits its rawContent verbatim. Used by…
- [SVG](transformations.svg) — SVG serialization for vector-graphics output.
- [TOML](transformations.toml) — TOML serialization.
- [YAML](transformations.yaml) — Pure YAML serialization. The backend walks docast.Document.children for RawBlock(text/yaml) and emits the rawContent verbatim. Used by universal-derivations to…

## Referenced by

### ← Domain

- [Backend URI](transformations.backendUri) — Stable string identifier the runner uses to look up the backend implementation. NOT a Kanonak URI — backends are TS code, not ontology entities.

### ← Range

- [Format Target](transformations.formatTarget) — The OutputFormat this override applies to.
- [Outputs](transformations.outputs) — The set of OutputFormats this transformation can render. The runner rejects requests to render in a format outside this set.

---

*Generated from kanonak.org/transformations@3.22.0/OutputFormat. Edit the package, not this page.*
