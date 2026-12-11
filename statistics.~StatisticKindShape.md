*Node Shape*

# Statistic Kind Shape

A statistic states which it is, never Statistic itself.

[Node Shape](core-shacl.~NodeShape)

- **Target Class:** [Statistic](statistics.~Statistic)
- **Message:** A statistic states which it is, a mean, a mode, a standard deviation or a quantile, never Statistic itself.
- **Expression:**
  - **Operand:**
    - **Haystack:**
      - **Read Property:** [Type](core-rdf.type)
      - **Read Source:**
        - **Var Name:** input
    - **Needle:**
      - **Ref To:** [Statistic](statistics.~Statistic)

---

*Generated from kanonak.org/statistics@1.0.0/StatisticKindShape. Edit the package, not this page.*
