*Class*

# Binary Comparison

Abstract intermediate. Any two-operand boolean comparison — Equals / GreaterThan / LessThan / GreaterThanOrEqual / LessThanOrEqual / StartsWith. Not directly instantiable; authors instantiate one of the concrete subclasses below.

[Class](core-rdf.~Class)

- **Subclass Of:** [Expression](transformations.~Expression)

## Referenced by

### ← Domain

- [Compare Left](transformations.compareLeft) — Left operand expression. Required.
- [Compare Right](transformations.compareRight) — Right operand expression. Required.

### ← Subclass Of

- [Equals](transformations.~Equals) — Returns true when \`compareLeft\` and \`compareRight\` evaluate to equal values. URI equality for ReferenceKanonak / SubjectKanonak operands (compares publisher +…
- [Greater Than](transformations.~GreaterThan) — Returns true when \`compareLeft \> compareRight\` numerically. Both operands must be numbers; mixed kinds or non-numeric operands return false, so two dates…
- [Greater Than Or Equal](transformations.~GreaterThanOrEqual) — Returns true when \`compareLeft \>= compareRight\` numerically. Same operand semantics as \`GreaterThan\`.
- [Less Than](transformations.~LessThan) — Returns true when \`compareLeft \< compareRight\` numerically. Same operand semantics as \`GreaterThan\`.
- [Less Than Or Equal](transformations.~LessThanOrEqual) — Returns true when \`compareLeft \<= compareRight\` numerically. Same operand semantics as \`GreaterThan\`.
- [Ordered Comparison](transformations.~OrderedComparison) — Abstract intermediate. A two-operand boolean comparison whose ordering comes from a declared transitive property rather than numeric magnitude. Operands are…
- [Starts With](transformations.~StartsWith) — Returns true when the string \`compareLeft\` begins with the string \`compareRight\`, compared code point by code point, with no case folding and no Unicode…

---

*Generated from kanonak.org/transformations@3.23.0/BinaryComparison. Edit the package, not this page.*
