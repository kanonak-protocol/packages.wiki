*Class*

# Let

Binds \`letName\` to the result of evaluating \`letValue\` in the current environment, then evaluates \`letBody\` in the extended environment. Returns the body's result. The binding shadows any outer variable of the same name for the body's duration only — the original scope is unaffected after Let returns.

[Class](core-rdf.~Class)

- **Subclass Of:** [Expression](transformations.~Expression)

## Referenced by

### ← Domain

- [Let Body](transformations.letBody) — The Expression evaluated in the extended environment. Its result is what Let returns. Required.
- [Let Name](transformations.letName) — The variable name to bind. Required. Subsequent VarRef expressions inside \`letBody\` with this name resolve to the bound value.
- [Let Value](transformations.letValue) — The Expression whose evaluated result becomes the bound variable's value. Required.

---

*Generated from kanonak.org/transformations@3.21.0/Let. Edit the package, not this page.*
