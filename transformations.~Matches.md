*Class*

# Matches

Returns true when the string value of matchSource matches pattern, with XPath fn:matches semantics - unanchored (a substring match); authors write ^...$ for a whole-string match. The pattern language is the pinned RE2-compatible XSD-regex subset defined by the expression runtime; a pattern outside the subset is a loud evaluation error, never a silent false, and the subset excludes every construct that can backtrack catastrophically, so evaluation cost is linear in the input. A non-string matchSource is an error (a computation type confusion, not a falsified predicate).

[Class](core-rdf.~Class)

- **Subclass Of:** [Expression](transformations.~Expression)

## Referenced by

### ← Domain

- [Match Source](transformations.matchSource) — Expression yielding the string to test. Required.
- [Pattern](transformations.pattern) — The regular expression, as data rather than an expression, so a rule's pattern is fixed at authoring time and validated with the document. Flags are written as…

---

*Generated from kanonak.org/transformations@3.23.0/Matches. Edit the package, not this page.*
