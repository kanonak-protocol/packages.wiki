*Class*

# Epoch Count

Abstract intermediate. Reads the date or date-time \`temporalSource\` yields as a count of whole units since 1970-01-01, negative before it, so \`LessThan\` and its siblings order two of them and \`Subtract\` gives the time between them. It reads only the value's XSD 1.1 lexical form (XSD 1.1 Part 2, 3.3.7 and 3.3.9), with no surrounding whitespace, counting back from 1970 in the proleptic Gregorian calendar, where year 0 is 1 BCE. Anything else is an evaluation error naming what was found, never a value: a value that isn't a string, an empty list, so a value that may be absent is guarded with \`IsSet\`, a string outside the lexical form, a day its month doesn't have, and a count further than 2^53 - 1 from zero, beyond which a number no longer holds every whole value. Not directly instantiable; authors instantiate EpochMilliseconds or EpochDays.

[Class](core-rdf.~Class)

- **Subclass Of:** [Expression](transformations.~Expression)

## Referenced by

### ← Domain

- [Temporal Source](transformations.temporalSource) — Expression yielding the date or date-time, as a string in its lexical form. Required.

### ← Subclass Of

- [Epoch Days](transformations.~EpochDays) — Yields the calendar day an \`xsd:date\` names as the whole days since 1970-01-01. A time zone the value carries is read and ignored, so it counts the day as…
- [Epoch Milliseconds](transformations.~EpochMilliseconds) — Yields the instant an \`xsd:dateTime\` names as the whole milliseconds since 1970-01-01T00:00:00Z. The value must carry a time zone, since the instant of one…

---

*Generated from kanonak.org/transformations@3.23.0/EpochCount. Edit the package, not this page.*
