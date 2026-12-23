*Class*

# Uncertainty

Abstract base for what is known of an uncertain numeric quantity: a distribution, an interval or a statistic. A value always states one of its subclasses. Adopted from UncertML's AbstractUncertainty.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Ref To

- [Uncertainty Form Shape](statistics.~UncertaintyFormShape) — A value states its form, never Uncertainty itself.

### ← Subclass Of

- [Distribution](statistics.~Distribution) — Abstract base for a probability distribution of the quantity, stated as one family by that family's own parameters. What follows from them, such as a Beta…
- [Interval](statistics.~Interval) — Abstract base for two bounds and the probability its kind gives them. The kind is what the probability is a probability of, so a value always states one: a…
- [Statistic](statistics.~Statistic) — Abstract base for one number that summarizes the quantity: of a distribution where it states no sample size, or computed from a sample where it does.

### ← Target Class

- [Uncertainty Form Shape](statistics.~UncertaintyFormShape) — A value states its form, never Uncertainty itself.

---

*Generated from kanonak.org/statistics@1.0.0/Uncertainty. Edit the package, not this page.*
