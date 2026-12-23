*Class*

# Table Row

One row in a Table. \`tableCells\` is the ordered list of cell contents — each cell may be any Inline (Text, ResourceLink) or Block (nested PropertyList, RawBlock) the renderer produces. Backends iterate cells positionally and dispatch on each cell's runtime kind.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← AST Class

- [render-value](universal-derivations.render-value)

### ← Domain

- [Table Cells](document-ast.tableCells) — Ordered list of cell contents. List-valued; range is \`rdfs.Resource\` to permit the polymorphic Inline/Block mix (same convention as…

### ← Range

- [Table Rows](document-ast.tableRows) — Ordered list of TableRow entries.

---

*Generated from kanonak.org/document-ast@1.5.0/TableRow. Edit the package, not this page.*
