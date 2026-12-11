*Node Shape*

# Statistic Shape

A statistic states one value, and at most one sample size of at least 1.

[Node Shape](core-shacl.~NodeShape)

- **Target Class:** [Statistic](statistics.~Statistic)
- **Property:**
  - **Path:** [Value](statistics.value)
  - **Min Count:** 1
  - **Max Count:** 1
  - **Datatype:** [Decimal](core-xsd.decimal)
  - **Path:** [Sample Size](statistics.sampleSize)
  - **Max Count:** 1
  - **Min Inclusive:** 1
  - **Datatype:** [Positive Integer](core-xsd.positiveInteger)

---

*Generated from kanonak.org/statistics@1.0.0/StatisticShape. Edit the package, not this page.*
