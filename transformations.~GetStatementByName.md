*Class*

# Get Statement By Name

Returns the first statement on \`inSubject\` whose predicate's local name matches \`byName\`, or undefined when no match exists. Used by the universal renderer's tabular emission to look up a row's statement for a given column when the column predicate is loop-bound. Matches by local name only — predicates from different packages with the same local name collide; safe inside a single subject's statement set where the local-name namespace is well-defined.

[Class](core-rdf.~Class)

- **Subclass Of:** [Expression](transformations.~Expression)

## Referenced by

### ← Domain

- [By Name](transformations.byName) — Expression yielding a string — the predicate local name to match. Required.
- [In Subject](transformations.inSubject) — Expression yielding a SubjectKanonak or EmbeddedKanonak whose statements will be searched. Required.

---

*Generated from kanonak.org/transformations@3.23.0/GetStatementByName. Edit the package, not this page.*
