*Output Format*

# YAML

Pure YAML serialization. The backend walks docast.Document.children for RawBlock(text/yaml) and emits the rawContent verbatim. Used by universal-derivations to expose every resource as YAML — the same representation the .kan.yml authoring file uses, but materialized per-resource via the derivation system. URL-form: .yaml extension on the canonical resource URL.

[Output Format](transformations.~OutputFormat)

- **Backend URI:** kanonak.org/transformations/yaml

---

*Generated from kanonak.org/transformations@3.21.0/yaml. Edit the package, not this page.*
