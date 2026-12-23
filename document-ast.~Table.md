*Class*

# Table

Tabular layout. \`tableColumnLabels\` is the ordered list of column header strings (the first label is conventionally an empty string when the leftmost column holds row identifiers rather than a property value). \`tableRows\` is the ordered list of rows. The renderer that produces a Table is responsible for keeping the column count consistent across rows; backends do not pad short rows or trim long ones.

[Class](core-rdf.~Class)

- **Subclass Of:** [Block](document-ast.~Block)

## Referenced by

### ← AST Class

- [render-value](universal-derivations.render-value)

### ← Domain

- [Table Column Labels](document-ast.tableColumnLabels) — Ordered list of column header strings. The number of entries sets the table's column count.
- [Table Rows](document-ast.tableRows) — Ordered list of TableRow entries.

---

*Generated from kanonak.org/document-ast@1.5.0/Table. Edit the package, not this page.*
