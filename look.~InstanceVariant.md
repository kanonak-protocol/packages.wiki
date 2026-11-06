*Class*

# Instance Variant

A conditional override that fires when an instance matches a WhenCondition. Used to swap tokens (or, rarely, the entire view) based on instance state — e.g., a thesis with status \`active\` accents green, with status \`retired\` accents gray. Variants layer on top of the class-level cascade.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Domain

- [When](look.when) — The predicate that gates this variant. When the condition matches the input instance, the variant's token / look overrides apply.

### ← Range

- [Variants](look.variants) — Optional list of conditional overrides. Each variant's WhenCondition is evaluated against the input instance; matching variants layer their token / look…

---

*Generated from kanonak.org/look@2.6.0/InstanceVariant. Edit the package, not this page.*
