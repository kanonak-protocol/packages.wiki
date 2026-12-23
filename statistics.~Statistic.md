*Class*

# Statistic

Abstract base for one number that summarizes the quantity: of a distribution where it states no sample size, or computed from a sample where it does.

[Class](core-rdf.~Class)

- **Subclass Of:** [Uncertainty](statistics.~Uncertainty)

## Referenced by

### ← Domain

- [Sample Size](statistics.sampleSize) — The number of observations a statistic or an interval was computed from. Absent where it describes a distribution, such as a model's or a belief's, rather than…
- [Value](statistics.value) — The statistic's value, in the quantity's units.

### ← Ref To

- [Statistic Kind Shape](statistics.~StatisticKindShape) — A statistic states which it is, never Statistic itself.

### ← Subclass Of

- [Mean](statistics.~Mean) — The arithmetic mean: a distribution's expected value, or the average of a sample's observations.
- [Mode](statistics.~Mode) — The most likely value: where a distribution's density peaks, or the value a sample holds most often.
- [Quantile](statistics.~Quantile) — The value the quantity is at most with the probability its level states: the median is the quantile at 0.5, and a 90% interval with equal tails is the…
- [Standard Deviation](statistics.~StandardDeviation) — The square root of the variance: a distribution's, or a sample's computed with n − 1 in its denominator. Never negative.

### ← Target Class

- [Statistic Kind Shape](statistics.~StatisticKindShape) — A statistic states which it is, never Statistic itself.
- [Statistic Shape](statistics.~StatisticShape) — A statistic states one value, and at most one sample size of at least 1.

---

*Generated from kanonak.org/statistics@1.0.0/Statistic. Edit the package, not this page.*
