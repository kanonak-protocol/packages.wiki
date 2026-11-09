*Class*

# Sort Key

A single sort criterion: the property to read off each input plus the sort direction. Properties whose value is a list or a reference are not sortable — the loader errors. When the property is absent on some instances, those instances sort last for ascending order and first for descending order; this is fixed convention rather than configurable, since making it configurable invites four different "missing-value" policies for no real benefit.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Domain

- [By Property](transformations.byProperty) — Reference to the Property whose value is read off each input as the sort key.
- [Order](transformations.order) — Sort direction — references one of the named SortOrder instances.

### ← Range

- [Sort By](transformations.sortBy) — Ordered list of sort criteria. The first SortKey is the primary sort; subsequent SortKeys break ties. No default sort — when sortBy is absent the runner binds…

---

*Generated from kanonak.org/transformations@3.21.0/SortKey. Edit the package, not this page.*
