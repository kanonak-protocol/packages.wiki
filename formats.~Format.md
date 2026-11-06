*Class*

# Format

A canonical name for a derivation target format. Instances of Format are referenced by \`derivations.Derivation.format\` to declare what kind of artifact a transformation produces.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Instances (12)

- [C\#](formats.c-sharp)
- [DynamoDB JSON](formats.dynamodb-json) — DynamoDB attribute-value JSON — the \`{ "S": … } / { "N": … } / { "M": … } / { "L": … }\` dialect consumed by \`PutItem\` / \`BatchWriteItem\` and the CloudFormation…
- [HTML](formats.html)
- [JSON](formats.json)
- [Markdown](formats.markdown)
- [Python](formats.python)
- [Rust](formats.rust)
- [Stylesheet](formats.stylesheet) — CSS stylesheet — a separate derivable artifact alongside the structural HTML output. universal-look binds a baseline stylesheet derivation at…
- [SVG](formats.svg)
- [TypeScript](formats.typescript)
- [XML](formats.xml)
- [YAML](formats.yaml)

## Referenced by

### ← Domain

- [File Extension](formats.fileExtension) — Conventional file extension including the leading dot (e.g. \`.html\`, \`.ts\`). Optional — some formats are embedded rather than persisted as files.
- [Latest URL Behavior](formats.latestUrlBehavior) — How a server should respond to a latest-form URL of this format. \`serve\` for human-facing formats — return latest content at the latest URL, so users can…
- [Media Type](formats.mediaType) — IANA media type for this format (e.g. \`text/html\`, \`application/json\`). Used by runtimes to set Content-Type headers and by file-system consumers to choose…

### ← Range

- [Format](derivation.format) — The target format produced by this derivation. References a canonical Format instance from \`kanonak.org/formats@1.0.0\` or a publisher extension thereof.

---

*Generated from kanonak.org/formats@1.4.0/Format. Edit the package, not this page.*
