*Class*

# Resource Link

A clickable link to another Kanonak resource. \`target\` carries the resource being linked to (an ObjectProperty value at the transformation level resolves to a ReferenceKanonak; backends serialize its canonical URI). \`linkLabel\` is the optional display text — backends fall back to a label derived from the target's display label or local name when omitted.

[Class](core-rdf.~Class)

- **Subclass Of:** [Inline](document-ast.~Inline)

## Referenced by

### ← AST Class

- [any-resource-renderer](universal-derivations.any-resource-renderer)
- [render-value](universal-derivations.render-value)

### ← Domain

- [Link Label](document-ast.linkLabel) — Optional display text for the link. When absent, backends fall back to a label derived from the target's \`rdfs.label\`, \`rdfs.comment\`, or local name —…
- [Link Tooltip](document-ast.linkTooltip) — Optional hover-text for the link. HTML backends emit this as the anchor's \`title=\` attribute; Markdown backends emit it as the optional title slot of the link…
- [Target](document-ast.target) — The resource being linked to. Backends serialize this as the target's canonical URI (publisher/package@version/name). Required.

---

*Generated from kanonak.org/document-ast@1.5.0/ResourceLink. Edit the package, not this page.*
