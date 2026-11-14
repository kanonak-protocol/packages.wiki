*Class*

# List Item At

Returns the source list's element at the (0-based) \`itemIndex\`, or undefined if the index is out of bounds. Used to access individual positions of a \`WindowedMap\`'s windowVar list (e.g. window\[0\] for the first element of the current window) and elsewhere when an author needs positional list access. Out-of-bounds is silent undefined (matches PropertyRead's semantic for missing properties). Authors who want loud failure should validate windowSize / source length elsewhere.

[Class](core-rdf.~Class)

- **Subclass Of:** [List-Sourced Expression](transformations.~ListSourcedExpression)

## Referenced by

### ← Domain

- [Item Index](transformations.itemIndex) — Expression yielding a non-negative integer. The 0-based position in the source list to return. Required.

---

*Generated from kanonak.org/transformations@3.23.0/ListItemAt. Edit the package, not this page.*
