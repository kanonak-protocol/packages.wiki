*Class*

# Scan

Running-aggregation iterator. For a source \`\[s\_0, s\_1, …, s\_{n-1}\]\`, evaluates \`initialState\` once at scan start to seed the accumulator, then evaluates \`accumulate\` once per element with \`stateVar\` bound to the running accumulator and \`elementVar\` bound to the current element. The body's result is BOTH emitted AND threaded as the next iteration's accumulator. Use for cumulative aggregations that windowing can't express: running sum / max / min, cumulative confidence shift, rolling state machines (where each step's output depends on the prior state), running deltas. Different shape from WindowedMap — Scan sees a \*running aggregation\*, WindowedMap sees a \*window of elements\*. Source of length 0 emits nothing (silent empty). \`initialState\` is evaluated once at scan start, not per-element — natural reduce semantic.

[Class](core-rdf.~Class)

- **Subclass Of:** [List-Sourced Expression](transformations.~ListSourcedExpression)

## Referenced by

### ← Domain

- [Accumulate](transformations.accumulate) — Expression evaluated once per source element with \`stateVar\` and \`elementVar\` in scope. Its result is BOTH the value emitted at this position AND the next…
- [Element Var](transformations.elementVar) — Name of the variable bound to the current element inside \`step\`. Required.
- [Initial State](transformations.initialState) — Expression evaluated once at scan start to seed the running accumulator. The body's first iteration sees this value bound to \`stateVar\`. Required.
- [State Var](transformations.stateVar) — Name of the variable bound to the running accumulator inside \`step\`. Initially holds \`initialState\`; after each step it holds the previous step's result.…

---

*Generated from kanonak.org/transformations@3.22.0/Scan. Edit the package, not this page.*
