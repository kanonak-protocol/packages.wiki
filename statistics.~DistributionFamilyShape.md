*Node Shape*

# Distribution Family Shape

A distribution states its family, never Distribution itself.

[Node Shape](core-shacl.~NodeShape)

- **Target Class:** [Distribution](statistics.~Distribution)
- **Message:** A distribution states its family, never Distribution itself.
- **Expression:**
  - **Operand:**
    - **Haystack:**
      - **Read Property:** [Type](core-rdf.type)
      - **Read Source:**
        - **Var Name:** input
    - **Needle:**
      - **Ref To:** [Distribution](statistics.~Distribution)

---

*Generated from kanonak.org/statistics@1.0.0/DistributionFamilyShape. Edit the package, not this page.*
