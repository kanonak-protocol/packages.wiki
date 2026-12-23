*Class*

# Source

A citeable piece of prior art that a Kanonak resource builds on or responds to - an external standard, an existing implementation, or a design discussion. A Source's display name and description use the conventional rdfs.label / rdfs.comment (and the universal documentation property for long-form prose); sourceUrl is the external URL where it can be read. The typed citation properties (buildsOn, informedBy, divergesFrom, conformsTo) point at it to record why it influenced the citing resource. External links live in sourceUrl, never inside a \[<!-- -->\[reference\]\] placeholder - those resolve Kanonak resources through the import closure, not URLs.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Class

- [CodeListShape](code-lists.~CodeListShape)

### ← Domain

- [Source Date](provenance.sourceDate) — ISO date (yyyy-mm-dd) on which the source was published or last relevant.
- [Source Digest](code-lists.sourceDigest) — The digest of the exact source bytes the entries were projected from, in the same \`sha256:\` form the lock file uses, so the projection can be verified and…
- [Source URL](provenance.sourceUrl) — The canonical external URL where the source can be read. External links belong here; \[<!-- -->\[reference\]\] placeholders in prose resolve only Kanonak resources and…
- [Source Version](code-lists.sourceVersion) — The source's own version marker, verbatim — a registry file date, a list version number. The package version is derived from the first source's publication…

### ← Range

- [Builds On](provenance.buildsOn) — Links a resource to prior art it directly builds upon. No domain is asserted - any resource (a protocol, a convention, a rule, a design decision) may cite what…
- [Diverges From](provenance.divergesFrom) — Links a resource to prior art it deliberately departs from or improves upon - records where this design chose differently and, via sourceDescription or an…
- [Informed By](provenance.informedBy) — Links a resource to background prior art that informed it without being a direct foundation. No domain is asserted.
- [Source](code-lists.source) — A source of truth the code list was projected from — an embedded prov.Standard carrying the registry's URL, the version it declared and the digest of its…

### ← Subclass Of

- [Discussion](provenance.~Discussion) — A design discussion, issue, or thread that informed a decision - an internal issue, a request for comments, a recorded conversation.
- [Implementation](provenance.~Implementation) — An existing system or tool whose approach is prior art - how others solved the same problem (for example, a package manager's deprecation or retraction model).
- [Standard](provenance.~Standard) — A formal, normative external specification - an IETF RFC, a W3C Recommendation, a published versioning or interchange standard.

---

*Generated from kanonak.org/provenance@1.2.0/Source. Edit the package, not this page.*
