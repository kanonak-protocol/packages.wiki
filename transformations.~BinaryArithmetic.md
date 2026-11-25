*Class*

# Binary Arithmetic

Abstract intermediate. Any binary numeric operation with \`arithLeft\` + \`arithRight\` operands. Not directly instantiable — authors instantiate one of Add / Subtract / Multiply / Divide.

[Class](core-rdf.~Class)

- **Subclass Of:** [Expression](transformations.~Expression)

## Referenced by

### ← Domain

- [Arith Left](transformations.arithLeft) — Left operand expression. Must yield a number at runtime.
- [Arith Right](transformations.arithRight) — Right operand expression. Must yield a number at runtime.

### ← Subclass Of

- [Add](transformations.~Add) — Returns left + right.
- [Divide](transformations.~Divide) — Returns left / right. Divide-by-zero raises a runtime error — guard with a When if the right operand can be zero.
- [Maximum](math.~Maximum) — The greater of arithLeft and arithRight (pairwise, two-operand). Named in full to distinguish it from tx.Max (list aggregate); the pairwise form, e.g.…
- [Minimum](math.~Minimum) — The lesser of arithLeft and arithRight (pairwise, two-operand). Named in full to distinguish it from tx.Min, which REDUCES a single list-valued source; this is…
- [Modulo](math.~Modulo) — The remainder of arithLeft divided by arithRight, computed as a - b \* floor(a / b) so the result takes the sign of the divisor (floored modulo - deterministic…
- [Multiply](transformations.~Multiply) — Returns left \* right.
- [Power](math.~Power) — arithLeft raised to arithRight - base ^ exponent.
- [Subtract](transformations.~Subtract) — Returns left - right.

---

*Generated from kanonak.org/transformations@3.24.0/BinaryArithmetic. Edit the package, not this page.*
