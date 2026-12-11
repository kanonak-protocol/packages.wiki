*Node Shape*

# Uncertainty Form Shape

A value states its form, never Uncertainty itself.

[Node Shape](core-shacl.~NodeShape)

- **Target Class:** [Uncertainty](statistics.~Uncertainty)
- **Message:** An uncertainty states its form, a distribution, an interval or a statistic, never Uncertainty itself.
- **Expression:**
  - **Operand:**
    - **Haystack:**
      - **Read Property:** [Type](core-rdf.type)
      - **Read Source:**
        - **Var Name:** input
    - **Needle:**
      - **Ref To:** [Uncertainty](statistics.~Uncertainty)

---

*Generated from kanonak.org/statistics@1.0.0/UncertaintyFormShape. Edit the package, not this page.*
