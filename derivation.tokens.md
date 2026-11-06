*Object Property*

# Tokens

Visual token overrides for instances of this class. Value is an embedded resource whose statements are (Token URI, value) pairs — e.g., \`look.accent: "hsl(200, 65%, 55%)"\`. Token classes and canonical token instances are defined in kanonak.org/look-tokens@1.0.0. Class-hierarchy merge: tokens cascade from rdfs.Resource defaults through the class hierarchy in BFS order with multi-type fan-out; first class encountered that declares a given token key wins. Per-instance override of a specific token key wins; keys not overridden continue to inherit through the cascade.

[Object Property](core-owl.~ObjectProperty)

- **Domain:** [Resource](core-rdf.~Resource)
- **Range:** [Resource](core-rdf.~Resource)

---

*Generated from kanonak.org/derivation@1.3.0/tokens. Edit the package, not this page.*
