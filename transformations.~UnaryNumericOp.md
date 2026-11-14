*Class*

# Unary Numeric Op

Abstract intermediate for one-operand numeric operations (Abs, Negate). Operand must yield a number at runtime; non-numeric operands raise a runtime error (matches the strict-numeric pattern of the BinaryArithmetic family).

[Class](core-rdf.~Class)

- **Subclass Of:** [Expression](transformations.~Expression)

## Referenced by

### ← Domain

- [Value](transformations.value) — Numeric expression. Required.

### ← Subclass Of

- [Abs](transformations.~Abs) — Returns the absolute value of \`value\`. Unblocks the magnitude- vs-threshold pattern (\`abs(delta) \>= 0.005\`) without the \`Multiply(x, x) \>= threshold \*…
- [Ceil](math.~Ceil) — The smallest integer not less than the operand (rounds toward positive infinity).
- [Exp](math.~Exp) — Euler's number raised to the operand - e ^ value. Total over the reals.
- [Floor](math.~Floor) — The largest integer not greater than the operand (rounds toward negative infinity).
- [Ln](math.~Ln) — Natural logarithm (base e) of the operand. The operand must be strictly positive at runtime.
- [Log10](math.~Log10) — Base-10 logarithm of the operand. The operand must be strictly positive at runtime.
- [Negate](transformations.~Negate) — Returns \`-value\` (unary negation).
- [Round](math.~Round) — The nearest integer to the operand, rounding halves away from zero (so 2.5 -\> 3, -2.5 -\> -3). The tie rule is fixed for determinism; other rounding modes are…
- [Sign](math.~Sign) — The sign of the operand - -1 if negative, 0 if zero, 1 if positive.
- [Sqrt](math.~Sqrt) — Non-negative square root of the operand. The operand must be non-negative at runtime.

---

*Generated from kanonak.org/transformations@3.23.0/UnaryNumericOp. Edit the package, not this page.*
