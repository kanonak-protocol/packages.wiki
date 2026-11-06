*Class*

# Validation Result

One finding: which focus node, which property path, which constraint component, at what severity, with what offending value and message. The structured, machine-checkable refusal — the report names exactly what failed and why, by URI, not by prose. Mirrors sh:ValidationResult.

[Class](core-rdf.~Class)

- **Subclass Of:** [Resource](core-rdf.~Resource)

## Referenced by

### ← Domain

- [Focus Node](core-shacl.focusNode) — The node that failed the constraint. Mirrors sh:focusNode.
- [Result Message](core-shacl.resultMessage) — Human-readable description of the finding — the PropertyShape's message when it declares one, else evaluator-generated text. Mirrors sh:resultMessage.
- [Result Path](core-shacl.resultPath) — The path whose values violated the constraint: the shape's sh:path, a property or a path expression written inline. Absent for node-level findings (e.g. a…
- [Result Severity](core-shacl.resultSeverity) — The severity of this finding — the source shape's declared severity, or Violation by default. Mirrors sh:resultSeverity.
- [Source Constraint Component](core-shacl.sourceConstraintComponent) — WHICH kind of constraint failed, as a reference to a ConstraintComponent member — the discriminant that makes a report operable without parsing messages.…
- [Source Shape](core-shacl.sourceShape) — The shape whose constraint produced this finding. Absent when no shape did: a key violation comes from a class's owl.hasKey. Mirrors sh:sourceShape.
- [Value](core-shacl.value) — The offending value — the specific value that violated the constraint, when one exists (a minCount violation has none). For a key violation, the other instance…

### ← Range

- [Result](core-shacl.result) — A ValidationResult carried by this report. One result per violated constraint per focus node. Mirrors sh:result.

---

*Generated from kanonak.org/core-shacl@1.8.0/ValidationResult. Edit the package, not this page.*
