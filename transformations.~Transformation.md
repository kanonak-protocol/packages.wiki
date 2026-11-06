*Class*

# Transformation

Abstract description of how to derive output Artifacts from input instances. Not directly instantiable — authors instantiate one of the two concrete subclasses (InstanceTransformation or SetTransformation), which differ in the cardinality of the input binding their \`rule\` and \`artifactName\` see.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Domain

- [Artifact Name](transformations.artifactName) — Expression that yields the Artifact's filename stem (no directory, no extension). Evaluated in the same environment as \`rule\` — \`input\` for…
- [Format Overrides](transformations.formatOverrides) — Per-format adjustments (metadata key filtering, key renames, trailing-newline policy) applied by the backend during serialization.
- [Input Pattern](transformations.inputPattern) — Selector that picks which input subjects this Transformation operates on.
- [Outputs](transformations.outputs) — The set of OutputFormats this transformation can render. The runner rejects requests to render in a format outside this set.
- [Rule](transformations.rule) — Expression that yields a docast.Document. The runner hands the Document to the format-specific backend, which serializes it to bytes for the target output…

### ← Subclass Of

- [Instance Transformation](transformations.~InstanceTransformation) — Per-instance transformation. The runner finds every input matching the InputPattern, then evaluates \`rule\` and \`artifactName\` once per match with \`input\`…
- [Set Transformation](transformations.~SetTransformation) — Aggregate transformation operating on the matched SET of inputs. Without \`partitionBy\`, the runner evaluates \`rule\` and \`artifactName\` once with \`inputs\`…

---

*Generated from kanonak.org/transformations@3.20.0/Transformation. Edit the package, not this page.*
