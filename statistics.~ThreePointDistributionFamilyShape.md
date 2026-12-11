*Node Shape*

# Three-Point Distribution Family Shape

A three-point distribution states its family, never ThreePointDistribution itself.

[Node Shape](core-shacl.~NodeShape)

- **Target Class:** [Three-Point Distribution](statistics.~ThreePointDistribution)
- **Message:** A three-point distribution states its family, triangular or PERT, never ThreePointDistribution itself.
- **Expression:**
  - **Operand:**
    - **Haystack:**
      - **Read Property:** [Type](core-rdf.type)
      - **Read Source:**
        - **Var Name:** input
    - **Needle:**
      - **Ref To:** [Three-Point Distribution](statistics.~ThreePointDistribution)

---

*Generated from kanonak.org/statistics@1.0.0/ThreePointDistributionFamilyShape. Edit the package, not this page.*
