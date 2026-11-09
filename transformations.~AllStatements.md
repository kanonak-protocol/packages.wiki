*Class*

# All Statements

Yields the list of every statement on a subject. Source typically resolves to a SubjectKanonak (e.g. a VarRef to \`input\` inside an InstanceTransformation rule, or a ResolveRef output). The returned list contains IStatement objects that can be iterated with ForEach and inspected with StatementPredicate / StatementValue.

[Class](core-rdf.~Class)

- **Subclass Of:** [Expression](transformations.~Expression)

## Referenced by

### ← Domain

- [Statements Of](transformations.statementsOf) — Expression yielding the subject whose statements to enumerate. Must resolve to a Kanonak with a \`statement\[\]\` collection (Subject or Embedded). Otherwise the…

---

*Generated from kanonak.org/transformations@3.21.0/AllStatements. Edit the package, not this page.*
