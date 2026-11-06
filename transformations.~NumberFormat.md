*Class*

# Number Format

Render a number in a named presentation style at a chosen precision — the numeric sibling of DateFormat. Scaling happens INSIDE the formatter, so a stored NAV fraction like 0.0696 renders as 6.96% with no author-side multiplication and therefore no binary floating-point artifact: hand-multiplying by 100 first yields 6.959999999999999, whose length is unbounded and can overflow a fixed-viewBox tile. Returns the empty string when the source is absent or not numeric, so authors can wrap the result in a Fallback the same way they do for DateFormat.

[Class](core-rdf.~Class)

- **Subclass Of:** [Expression](transformations.~Expression)

## Referenced by

### ← Domain

- [Currency Code](transformations.currencyCode) — ISO 4217 code selecting the symbol for the \`currency\` style (USD, EUR, GBP, JPY). Defaults to USD. Ignored by every other style.
- [Fraction Digits](transformations.fractionDigits) — Digits after the decimal point, applied AFTER any style scaling. Fixed precision, so trailing zeros are preserved — a stored 1.0000 formatted with 4 renders…
- [Number Source](transformations.numberSource) — Expression yielding the number to format.
- [Number Style](transformations.numberStyle) — The presentation style. Orthogonal to fractionDigits, so any style composes with any precision rather than needing one named format per pair. Supported values:…

---

*Generated from kanonak.org/transformations@3.20.0/NumberFormat. Edit the package, not this page.*
