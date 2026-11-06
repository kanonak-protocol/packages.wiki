*Object Property*

# Expand

Optional reference to a named Diagram that each node EXPANDS into as its own sub-diagram — recursion. The referenced Diagram may reference itself, giving arbitrary depth bounded by a cycle guard (a node already on the expansion path) and a max-depth guard; when a guard trips, the node collapses to its identity tile. Explicit (not implicit), so expansion happens only where a facet asks for it.

[Object Property](core-owl.~ObjectProperty)

- **Domain:** [Facet](look.~Facet)
- **Range:** [Diagram](look.~Diagram)

---

*Generated from kanonak.org/look@2.6.0/expand. Edit the package, not this page.*
