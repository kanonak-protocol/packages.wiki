*Class*

# Statement Value

Yields a string representation of the statement's object, dispatching on the statement subtype: - StringStatement / NumberStatement / BooleanStatement → the literal's lexical form. - ReferenceStatement → the referenced subject's local name (use a Concat / explicit primitive composition for richer rendering like full URIs or hyperlinks). - EmbeddedStatement → a brief placeholder string indicating an embedded resource is present. - ListStatement → comma-joined renderings of the members. Sufficient for first-pass universal rendering. Consumers that need richer per-subtype dispatch should compose lower-level primitives instead.

[Class](core-rdf.~Class)

- **Subclass Of:** [Expression](transformations.~Expression)

## Referenced by

### ← Domain

- [Value Of](transformations.valueOf) — Expression yielding the statement whose object value to render. Typically a VarRef to the loop variable of an iteration over AllStatements.

---

*Generated from kanonak.org/transformations@3.20.0/StatementValue. Edit the package, not this page.*
