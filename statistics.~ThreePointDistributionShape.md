*Node Shape*

# Three-Point Distribution Shape

A three-point distribution states one minimum, mode and maximum, its minimum below its maximum and its mode between them.

[Node Shape](core-shacl.~NodeShape)

- **Target Class:** [Three-Point Distribution](statistics.~ThreePointDistribution)
- **Message:** A distribution's minimum must be below its maximum, with its mode from its minimum to its maximum.
- **Property:**
  - **Path:** [Minimum](statistics.minimum)
  - **Min Count:** 1
  - **Max Count:** 1
  - **Datatype:** [Decimal](core-xsd.decimal)
  - **Path:** [Mode](statistics.mode)
  - **Min Count:** 1
  - **Max Count:** 1
  - **Datatype:** [Decimal](core-xsd.decimal)
  - **Path:** [Maximum](statistics.maximum)
  - **Min Count:** 1
  - **Max Count:** 1
  - **Datatype:** [Decimal](core-xsd.decimal)
- **Expression:**
  - **Operands:**
    - **Compare Left:**
      - **Read Property:** [Minimum](statistics.minimum)
      - **Read Source:**
        - **Var Name:** input
    - **Compare Right:**
      - **Read Property:** [Maximum](statistics.maximum)
      - **Read Source:**
        - **Var Name:** input
    - **Compare Left:**
      - **Read Property:** [Minimum](statistics.minimum)
      - **Read Source:**
        - **Var Name:** input
    - **Compare Right:**
      - **Read Property:** [Mode](statistics.mode)
      - **Read Source:**
        - **Var Name:** input
    - **Compare Left:**
      - **Read Property:** [Mode](statistics.mode)
      - **Read Source:**
        - **Var Name:** input
    - **Compare Right:**
      - **Read Property:** [Maximum](statistics.maximum)
      - **Read Source:**
        - **Var Name:** input

---

*Generated from kanonak.org/statistics@1.0.0/ThreePointDistributionShape. Edit the package, not this page.*
