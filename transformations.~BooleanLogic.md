*Class*

# Boolean Logic

Abstract intermediate for n-ary boolean composition (And, Or). Both subclasses short-circuit — And stops on the first non- true operand; Or stops on the first true operand.

[Class](core-rdf.~Class)

- **Subclass Of:** [Expression](transformations.~Expression)

## Referenced by

### ← Domain

- [Operands](transformations.operands) — List of boolean expressions. Authored as a YAML list. Empty operand lists evaluate to the identity of the operation: \`And\` over \[\] is true (vacuous); \`Or\` over…

### ← Subclass Of

- [And](transformations.~And) — Returns true when EVERY operand evaluates to true. Short- circuits on the first non-true operand (so later operands with side-effecting Traverse / ResolveRef…
- [Or](transformations.~Or) — Returns true when ANY operand evaluates to true. Short- circuits on the first true operand. Empty operand list returns false (vacuous).

---

*Generated from kanonak.org/transformations@3.21.0/BooleanLogic. Edit the package, not this page.*
