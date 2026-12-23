*Class*

# Badge

A small styled annotation rendered next to its surrounding inline content — the natural shape for "this resource is of type X" tags next to a heading, status pills, version chips, etc. \`badgeLabel\` is the visible text. \`badgeTarget\` is optional — when set, the badge is clickable and backends serialize it as a canonical URI link (the same target convention as ResourceLink). \`badgeTooltip\` populates the hover tooltip (\`title=\` in HTML, link-title in Markdown). The universal renderer emits one Badge per \`rdf:type\` value next to the resource's H1; publisher transformations can emit Badges for any other annotation a domain wants to surface (status, deprecation marker, version, etc.). HTML backends render Badge as a styled chip; Markdown backends render it as the link form (or the bare label when no target) so the text round-trips cleanly through plaintext readers.

[Class](core-rdf.~Class)

- **Subclass Of:** [Inline](document-ast.~Inline)

## Referenced by

### ← AST Class

- [any-resource-renderer](universal-derivations.any-resource-renderer)

### ← Domain

- [Badge Label](document-ast.badgeLabel) — Required visible text for the badge. Backends render it inside the chip / link.
- [Badge Target](document-ast.badgeTarget) — Optional clickable target — the resource the badge links to. Same shape as \`ResourceLink.target\`: backends serialize this as the target's canonical URI. When…
- [Badge Tooltip](document-ast.badgeTooltip) — Optional hover-text for the badge. HTML backends emit as \`title=\` on the chip; Markdown backends emit as the link-title slot. Conventionally populated with the…

---

*Generated from kanonak.org/document-ast@1.5.0/Badge. Edit the package, not this page.*
