*Output Format*

# Stylesheet

CSS stylesheet output. The backend walks docast.Document.children for the first RawBlock with mediaType=text/css and emits its rawContent verbatim. Used by universal-derivations to ship the protocol-level baseline CSS as a derivable artifact alongside the structural HTML — every Kanonak Browser implementation fetches both and renders them together, guaranteeing cross- consumer visual coherence.

[Output Format](transformations.~OutputFormat)

- **Backend URI:** kanonak.org/transformations/stylesheet

## Referenced by

### ← Outputs

- [any-resource-stylesheet](universal-derivations.any-resource-stylesheet) — The stylesheet of a resource whose class declares no look, styling what any-resource-renderer emits: links, badges and property lists. Its rules for the look's…

---

*Generated from kanonak.org/transformations@3.24.0/stylesheet. Edit the package, not this page.*
