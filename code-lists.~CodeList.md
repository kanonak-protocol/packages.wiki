*Class*

# Code List

The provenance record of one projected code list — exactly one per generated package. It names the source the entries were read from, the source's own version and the digest of the bytes read, and the producer that projected them, so the package can be verified against its source and regenerated identically.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Domain

- [Entry Class](code-lists.entryClass) — The class (or classes) the list's entries are instances of.
- [Entry Count](code-lists.entryCount) — How many entries the package holds. A quick integrity check against the source, and a signal of the list's size before fetching it.
- [Producer](code-lists.producer) — The name of the producer plugin that projected this list, as registered in the producers workspace of the code-lists repository.
- [Source](code-lists.source) — A source of truth the code list was projected from — an embedded prov.Standard carrying the registry's URL, the version it declared and the digest of its…

### ← Target Class

- [CodeListShape](code-lists.~CodeListShape)

---

*Generated from kanonak.org/code-lists@1.3.0/CodeList. Edit the package, not this page.*
