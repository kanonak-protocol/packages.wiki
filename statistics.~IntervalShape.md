*Node Shape*

# Interval Shape

An interval states one lower and one upper bound, the lower at most the upper, and one probability level between 0 and 1.

[Node Shape](core-shacl.~NodeShape)

- **Target Class:** [Interval](statistics.~Interval)
- **Message:** An interval's lower bound must be at most its upper bound.
- **Property:**
  - **Path:** [Lower Bound](statistics.lowerBound)
  - **Min Count:** 1
  - **Max Count:** 1
  - **Datatype:** [Decimal](core-xsd.decimal)
  - **Path:** [Upper Bound](statistics.upperBound)
  - **Min Count:** 1
  - **Max Count:** 1
  - **Datatype:** [Decimal](core-xsd.decimal)
  - **Path:** [Probability Level](statistics.probabilityLevel)
  - **Min Count:** 1
  - **Max Count:** 1
  - **Min Exclusive:** 0
  - **Max Exclusive:** 1
  - **Datatype:** [Decimal](core-xsd.decimal)
  - **Path:** [Sample Size](statistics.sampleSize)
  - **Max Count:** 1
  - **Min Inclusive:** 1
  - **Datatype:** [Positive Integer](core-xsd.positiveInteger)
- **Expression:**
  - **Compare Left:**
    - **Read Property:** [Lower Bound](statistics.lowerBound)
    - **Read Source:**
      - **Var Name:** input
  - **Compare Right:**
    - **Read Property:** [Upper Bound](statistics.upperBound)
    - **Read Source:**
      - **Var Name:** input

---

*Generated from kanonak.org/statistics@1.0.0/IntervalShape. Edit the package, not this page.*
