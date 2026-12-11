*Node Shape*

# Uniform Distribution Shape

A uniform distribution states one minimum and one maximum, its minimum below its maximum.

[Node Shape](core-shacl.~NodeShape)

- **Target Class:** [Uniform Distribution](statistics.~UniformDistribution)
- **Message:** A uniform distribution's minimum must be below its maximum.
- **Property:**
  - **Path:** [Minimum](statistics.minimum)
  - **Min Count:** 1
  - **Max Count:** 1
  - **Datatype:** [Decimal](core-xsd.decimal)
  - **Path:** [Maximum](statistics.maximum)
  - **Min Count:** 1
  - **Max Count:** 1
  - **Datatype:** [Decimal](core-xsd.decimal)
- **Expression:**
  - **Compare Left:**
    - **Read Property:** [Minimum](statistics.minimum)
    - **Read Source:**
      - **Var Name:** input
  - **Compare Right:**
    - **Read Property:** [Maximum](statistics.maximum)
    - **Read Source:**
      - **Var Name:** input

---

*Generated from kanonak.org/statistics@1.0.0/UniformDistributionShape. Edit the package, not this page.*
