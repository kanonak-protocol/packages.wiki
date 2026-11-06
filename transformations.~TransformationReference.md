*Class*

# Transformation Reference

A 4-tuple identifying a published Transformation by its canonical URI: publisher + package + version + name. Used by other vocabulary packages (e.g. derivations) to point at a transformation without inlining or re-declaring it. The tuple resolves to a SubjectKanonak whose type is Transformation (concretely: InstanceTransformation or SetTransformation) when looked up against a repository. All four fields are required. Versionless references would defeat the point of the cross-package binding — if you don't pin a version, an upstream republish silently changes consumer behavior. Authors who want range-based version selection should encode that at a higher level (e.g. a publisher's site curation), not in the pointed-at reference.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Domain

- [Name](transformations.name) — Local name of the referenced transformation within its package.
- [Package](transformations.package) — Package name segment (e.g. \`universal-derivations\`).
- [Publisher](transformations.publisher) — Publisher segment of the referenced transformation's URI (e.g. \`kanonak.org\`).
- [Version](transformations.version) — Pinned semantic version, formatted \`M.m.p\` (e.g. \`1.0.0\`). Required — versionless references are intentionally not supported here.

### ← Range

- [Transformation](derivation.transformation) — Pointer to the published transformation that produces the artifact. Resolves at lookup time via TransformationReference's publisher / package / version / name…
- [Transformation](site.transformation) — Reference to the SetTransformation that produces the aggregate artifact. The transformation's inputPattern.matchesClass should match scopeClass (or be an…

---

*Generated from kanonak.org/transformations@3.20.0/TransformationReference. Edit the package, not this page.*
