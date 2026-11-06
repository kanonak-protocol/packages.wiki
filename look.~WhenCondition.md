*Class*

# When Condition

A predicate matching an instance's property value. v0.1 supports only equality matching (property + equals). More complex predicates (numeric thresholds, multi-property logic) fall through to custom transformations.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Domain

- [Equals](look.equals) — The value the property must equal for the condition to match.
- [Property](look.property) — The property of the input instance to test.

### ← Range

- [When](look.when) — The predicate that gates this variant. When the condition matches the input instance, the variant's token / look overrides apply.

---

*Generated from kanonak.org/look@2.6.0/WhenCondition. Edit the package, not this page.*
