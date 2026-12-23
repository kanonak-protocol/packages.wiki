*Datatype Property*

# Link Tooltip

Optional hover-text for the link. HTML backends emit this as the anchor's \`title=\` attribute; Markdown backends emit it as the optional title slot of the link syntax: \`\[label\](url "tooltip")\`. Conventionally populated by transformations with the target's \`rdfs.comment\` so a reader can skim definitions without leaving the page.

[Datatype Property](core-owl.~DatatypeProperty)

- **Domain:** [Resource Link](document-ast.~ResourceLink)
- **Range:** [String](core-xsd.string)

## Referenced by

### ← Field

- [render-value](universal-derivations.render-value)

---

*Generated from kanonak.org/document-ast@1.5.0/linkTooltip. Edit the package, not this page.*
