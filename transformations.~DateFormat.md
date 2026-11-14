*Class*

# Date Format

Reformat an ISO 8601 datetime string into a named human-readable form. Source must yield a string parseable by JS Date (ISO 8601 is the safe lingua franca). Returns the empty string when the source is empty or unparseable, so authors can wrap the result in a Fallback to substitute a placeholder for missing dates.

[Class](core-rdf.~Class)

- **Subclass Of:** [Expression](transformations.~Expression)

## Referenced by

### ← Domain

- [Date Format](transformations.dateFormat) — Named output format. Supported values: - \`iso-date\` → 2024-01-15 - \`iso-datetime\` → 2024-01-15T08:30:00Z - \`short-date\` → Jan 15 - \`long-date\`…
- [Date Source](transformations.dateSource) — Expression yielding the ISO 8601 datetime string to reformat.

---

*Generated from kanonak.org/transformations@3.23.0/DateFormat. Edit the package, not this page.*
