*Node Shape*

# Interval Kind Shape

An interval states its kind, never Interval itself.

[Node Shape](core-shacl.~NodeShape)

- **Target Class:** [Interval](statistics.~Interval)
- **Message:** An interval states its kind, credible, confidence, prediction or coverage, never Interval itself.
- **Expression:**
  - **Operand:**
    - **Haystack:**
      - **Read Property:** [Type](core-rdf.type)
      - **Read Source:**
        - **Var Name:** input
    - **Needle:**
      - **Ref To:** [Interval](statistics.~Interval)

---

*Generated from kanonak.org/statistics@1.0.0/IntervalKindShape. Edit the package, not this page.*
