*Class*

# Build AST Node

Constructs a docast AST node of the declared \`astClass\` and binds fields via the \`set\` list. The result is an AST node ready for backend serialization (top of the rule tree typically builds a docast.Document).

[Class](core-rdf.~Class)

- **Subclass Of:** [Expression](transformations.~Expression)

## Referenced by

### ← Domain

- [AST Class](transformations.astClass) — The docast Class to instantiate (Document, Heading, RawBlock, etc.).
- [Set](transformations.set) — Field-by-field bindings that populate the constructed AST node.

---

*Generated from kanonak.org/transformations@3.22.0/BuildAstNode. Edit the package, not this page.*
