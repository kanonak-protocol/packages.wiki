*Class*

# Statement Object

Returns the raw value of a statement (ReferenceKanonak / EmbeddedKanonak / list / scalar) without string coercion. Companion to StatementPredicate; replaces StatementValue in rich-rendering paths that need to inspect or process the value structurally rather than just display it.

[Class](core-rdf.~Class)

- **Subclass Of:** [Expression](transformations.~Expression)

## Referenced by

### ← Domain

- [Statement Source](transformations.statementSource) — The Expression whose value is the statement to read. Required. Typically a VarRef bound to the loop variable of a ForEach over AllStatements.

---

*Generated from kanonak.org/transformations@3.24.0/StatementObject. Edit the package, not this page.*
