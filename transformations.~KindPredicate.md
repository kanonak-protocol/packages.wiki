*Class*

# Kind Predicate

Abstract intermediate for boolean predicates that branch on the runtime kind of a value (IsReference / IsEmbedded / IsList). Each subclass shares the same \`kindCheck\` slot — an Expression whose evaluated value's kind is being inspected. Mirrors the BinaryComparison / BooleanLogic / UnaryNumericOp pattern from earlier minor versions.

[Class](core-rdf.~Class)

- **Subclass Of:** [Expression](transformations.~Expression)

## Referenced by

### ← Domain

- [Kind Check](transformations.kindCheck) — The Expression whose runtime value's kind is being checked. Required for every KindPredicate subclass.

### ← Subclass Of

- [Is Boolean](transformations.~IsBoolean) — Boolean predicate. Returns true iff \`kindCheck\` evaluates to a runtime boolean. Companion to IsReference / IsEmbedded / IsList for leaf-level dispatch in…
- [Is Embedded](transformations.~IsEmbedded) — Boolean predicate. Returns true iff \`kindCheck\` evaluates to an EmbeddedKanonak (an inline resource owned by its parent). Used by renderers to decide whether…
- [Is List](transformations.~IsList) — Boolean predicate. Returns true iff \`kindCheck\` evaluates to a list (array). Used by renderers and analyzers to decide whether to iterate (ForEach / ListMap /…
- [Is Number](transformations.~IsNumber) — Boolean predicate. Returns true iff \`kindCheck\` evaluates to a runtime number (integer or decimal). Companion to IsReference / IsEmbedded / IsList for…
- [Is Reference](transformations.~IsReference) — Boolean predicate. Returns true iff \`kindCheck\` evaluates to a ReferenceKanonak (a value that points at another resource by URI). Used by renderers to decide…
- [Is String](transformations.~IsString) — Boolean predicate. Returns true iff \`kindCheck\` evaluates to a runtime string. Companion to IsReference / IsEmbedded / IsList for leaf-level dispatch in…

---

*Generated from kanonak.org/transformations@3.24.0/KindPredicate. Edit the package, not this page.*
