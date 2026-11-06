*Class*

# Distribution

A small SVG of a Beta probability density computed from the page instance's statistics — so a confidence reads as a shape, not just a number. \`alphaPath\` and \`betaPath\` resolve the Beta parameters; the optional \`metricPath\` marks the mean with a labeled line, and \`lowerPath\` / \`upperPath\` shade a credible interval under the curve. \`hueBy\` themes it. Designed to sit small and float beside prose like an article infographic. Ontology-neutral — the publisher supplies the paths into whatever holds the distribution parameters.

[Class](core-rdf.~Class)

- **Subclass Of:** [Band](look.~Band)

## Referenced by

### ← Domain

- [Alpha Path](look.alphaPath) — \`tx.Expression\` (same shape as metricPath) resolving to the Beta distribution's alpha (α) shape parameter, e.g. the confidence estimate's betaAlpha field.
- [Beta Path](look.betaPath) — \`tx.Expression\` (same shape as metricPath) resolving to the Beta distribution's beta (β) shape parameter, e.g. the confidence estimate's betaBeta field.

---

*Generated from kanonak.org/look@2.6.0/Distribution. Edit the package, not this page.*
