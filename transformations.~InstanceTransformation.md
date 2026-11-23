*Class*

# Instance Transformation

Per-instance transformation. The runner finds every input matching the InputPattern, then evaluates \`rule\` and \`artifactName\` once per match with \`input\` (singular) bound to the current instance. Cardinality is N matches → N artifacts (per declared output format). This is the canonical XSLT-style match-and-build shape.

[Class](core-rdf.~Class)

- **Subclass Of:** [Transformation](transformations.~Transformation)

## Instances (4)

- [any-resource-renderer](universal-derivations.any-resource-renderer)
- [any-resource-stylesheet](universal-derivations.any-resource-stylesheet) — The stylesheet of a resource whose class declares no look, styling what any-resource-renderer emits: links, badges and property lists. Its rules for the look's…
- [any-resource-svg](universal-derivations.any-resource-svg)
- [resource-to-attribute-value](universal-derivations.resource-to-attribute-value)

---

*Generated from kanonak.org/transformations@3.23.0/InstanceTransformation. Edit the package, not this page.*
