*Class*

# Interval

Abstract base for two bounds and the probability its kind gives them. The kind is what the probability is a probability of, so a value always states one: a credible, confidence, prediction or coverage interval. It says nothing of how the probability outside it is split between its two tails: equal tails are stated as two quantiles instead.

[Class](core-rdf.~Class)

- **Subclass Of:** [Uncertainty](statistics.~Uncertainty)

## Referenced by

### ← Domain

- [Lower Bound](statistics.lowerBound) — The interval's lower end. At most its upper bound.
- [Probability Level](statistics.probabilityLevel) — A probability between 0 and 1, both excluded. For an interval, the probability its kind gives it, 0.9 for a 90% interval. For a quantile, the probability that…
- [Sample Size](statistics.sampleSize) — The number of observations a statistic or an interval was computed from. Absent where it describes a distribution, such as a model's or a belief's, rather than…
- [Upper Bound](statistics.upperBound) — The interval's upper end. At least its lower bound.

### ← Ref To

- [Interval Kind Shape](statistics.~IntervalKindShape) — An interval states its kind, never Interval itself.

### ← Subclass Of

- [Confidence Interval](statistics.~ConfidenceInterval) — An interval made by a procedure that, over repeated samples, would contain the quantity's true value in the stated proportion of them. The level is a property…
- [Coverage Interval](statistics.~CoverageInterval) — An interval containing the true values of a measured quantity with the stated probability, given the information available, as the VIM defines it (2.36): the…
- [Credible Interval](statistics.~CredibleInterval) — An interval the quantity lies in with the stated probability, given what is known: a degree of belief about this quantity, as a Bayesian posterior or a…
- [Prediction Interval](statistics.~PredictionInterval) — An interval a future observation falls in with the stated probability, rather than a parameter or a true value: where next month's figure will land, not where…

### ← Target Class

- [Interval Kind Shape](statistics.~IntervalKindShape) — An interval states its kind, never Interval itself.
- [Interval Shape](statistics.~IntervalShape) — An interval states one lower and one upper bound, the lower at most the upper, and one probability level between 0 and 1.

---

*Generated from kanonak.org/statistics@1.0.0/Interval. Edit the package, not this page.*
