*Object Property*

# Sort By

Ordered list of sort criteria. The first SortKey is the primary sort; subsequent SortKeys break ties. No default sort — when sortBy is absent the runner binds inputs in the SDK's discovery order, which is deterministic but not semantically meaningful. SetTransformations that need predictable iteration (e.g. time-series) MUST declare sortBy.

[Object Property](core-owl.~ObjectProperty)

- **Domain:** [Input Pattern](transformations.~InputPattern)
- **Range:** [Sort Key](transformations.~SortKey)

---

*Generated from kanonak.org/transformations@3.22.0/sortBy. Edit the package, not this page.*
