*Class*

# Validation Report

The outcome of evaluating a shapes graph against a data scope, as graph data: a conforms verdict plus one ValidationResult per finding. Because a report is an authored resource rather than tool prose, it is round-trippable by any SHACL tool, queryable like any other graph data, and can be content-hashed and signed into a provenance chain. A conforming evaluation is a report with conforms true and no results. Mirrors sh:ValidationReport.

[Class](core-rdf.~Class)

- **Subclass Of:** [Resource](core-rdf.~Resource)

## Referenced by

### ← Domain

- [Conforms](core-shacl.conforms) — True when the evaluated data scope satisfies every shape — equivalently, when the report carries no results at Violation severity. Mirrors sh:conforms.
- [Result](core-shacl.result) — A ValidationResult carried by this report. One result per violated constraint per focus node. Mirrors sh:result.

---

*Generated from kanonak.org/core-shacl@1.8.0/ValidationReport. Edit the package, not this page.*
