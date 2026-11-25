*Class*

# Epoch Milliseconds

Yields the instant an \`xsd:dateTime\` names as the whole milliseconds since 1970-01-01T00:00:00Z. The value must carry a time zone, since the instant of one without is indeterminate, and one without is refused. A fraction of a second finer than a millisecond is floored, toward the earlier instant, so every evaluator gives the same whole number. \`24:00:00\` is the first instant of the next day. A date is not a date-time, and is refused.

[Class](core-rdf.~Class)

- **Subclass Of:** [Epoch Count](transformations.~EpochCount)

---

*Generated from kanonak.org/transformations@3.24.0/EpochMilliseconds. Edit the package, not this page.*
