*Class*

# Timeline

A chronological view of a versioned series. \`source\` is the class whose instances are placed on the time axis; \`orderBy\` is the date/datetime property to sort by (ascending — oldest first). Two render modes are selected by whether \`track\` + \`metricPath\` are present. Without them, the band renders the bare sequence — one clickable node per instance showing its order value, useful as a navigation axis. With them, the band renders a multi-series trajectory chart: \`track\` names the property on each instance holding the sub-resources to follow (aligned across versions by their stable resource key), \`metricPath\` is the \`tx.Expression\` evaluated on each tracked sub-resource to the numeric value plotted on the Y axis, and the optional \`hueBy\` expression supplies a per-series hue. The chart is ontology-neutral — the Y axis autoscales to the data unless \`axisMin\`/\`axisMax\` are declared; \`valueLabel\` prefixes the legend value; and \`lowerPath\`/\`upperPath\` add a shaded envelope between two metric paths per series. One line per tracked key spans the version sequence, with a legend reporting each series' latest value and its change from the first version. Used on a PackageView to show the shape of how a series evolved (e.g. every Thesis confidence across snapshot versions).

[Class](core-rdf.~Class)

- **Subclass Of:** [Band](look.~Band)

## Referenced by

### ← Domain

- [Axis Max](look.axisMax) — Optional fixed upper bound for the Timeline trajectory chart's Y axis. When omitted, the axis autoscales to the data.
- [Axis Min](look.axisMin) — Optional fixed lower bound for the Timeline trajectory chart's Y axis. When omitted, the axis autoscales to the data. Declare alongside axisMax to pin an…
- [Hue By](look.hueBy) — For the Timeline trajectory mode: an optional \`/\`-separated path from each tracked sub-resource to a numeric hue (0..360) used to theme that series' line. When…
- [Lower Path](look.lowerPath) — Optional \`tx.Expression\` (same shape as metricPath) to a per-point lower bound. When both lowerPath and upperPath resolve, the trajectory chart draws a shaded…
- [Metric Path](look.metricPath) — For the Timeline trajectory mode: a \`/\`-separated path resolved from each tracked sub-resource to the numeric value plotted on the Y axis. Each step matches a…
- [Track](look.track) — For the Timeline trajectory mode: the property on each source instance that holds the sub-resources to follow across the version series. Each referenced…
- [Upper Path](look.upperPath) — Optional \`tx.Expression\` (same shape as metricPath) to a per-point upper bound, paired with lowerPath to shade an envelope on the trajectory chart — e.g. the…
- [Value Label](look.valueLabel) — Optional short prefix shown before each series' value in the trajectory chart legend (e.g. "μ" to render "μ=0.74"). Domain-specific framing the publisher…

---

*Generated from kanonak.org/look@2.6.0/Timeline. Edit the package, not this page.*
