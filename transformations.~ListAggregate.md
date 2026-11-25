*Class*

# List Aggregate

Abstract intermediate. Reductions that take a list and yield a scalar (cardinality, sum, min, max). Subclasses add no extra properties — the difference is in the runner's reducer, not in authoring shape.

[Class](core-rdf.~Class)

- **Subclass Of:** [List-Sourced Expression](transformations.~ListSourcedExpression)

## Referenced by

### ← Subclass Of

- [Average](transformations.~Average) — Returns the arithmetic mean of \`source\` elements as an xsd:decimal. Result is always decimal — even when source elements are integer, average of \[1, 2\] yields…
- [Count](transformations.~Count) — Returns the cardinality of \`source\` as an integer. Source elements are not inspected — every list element counts, regardless of type.
- [Max](transformations.~Max) — Returns the largest numeric element of \`source\`. Same numeric and empty-source contract as Min.
- [Median](transformations.~Median) — Returns the middle of \`source\` elements once sorted, as an xsd:decimal: the middle element on an odd count, and on an even count the Average of the two middle…
- [Min](transformations.~Min) — Returns the smallest numeric element of \`source\`. Elements must be numeric. Empty source raises a runtime error (the minimum of the empty set is undefined;…
- [Sum](transformations.~Sum) — Returns the numeric sum of \`source\` elements. Elements must be numeric (xsd:integer or xsd:decimal); non-numeric elements raise a runtime error. Empty source…

---

*Generated from kanonak.org/transformations@3.24.0/ListAggregate. Edit the package, not this page.*
