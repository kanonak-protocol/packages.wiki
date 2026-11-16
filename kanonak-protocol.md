# Kanonak Protocol

The foundational specification of the Kanonak Protocol — the conventions, rules, and examples every Kanonak document obeys regardless of which vocabulary it uses. The protocol itself is modeled as the kanonak-protocol-spec resource within this package.

The **Kanonak Protocol** is an open protocol for defining, versioning, and sharing semantic ontologies across distributed publishers — no central registry required. The normative specification lives in [Kanonak Protocol](kanonak-protocol.kanonak-protocol-spec), whose conventions are grouped by concern: how URIs identify entities and map to canonical URLs, how fragments and query strings address embedded resources and view state, how publishers and packages are named, how a representation-independent canonical hash establishes package identity (conforming to [RFC 8785: JSON Canonicalization Scheme (JCS)](kanonak-protocol.rfc-8785-jcs)), how JSON carries an integer or a decimal exactly, how a client discovers a publisher's sources and versions, and how the look authoring surface declares presentation. Vocabulary-specific guidance lives in sibling `*-conventions` packages.

- [Kanonak Protocol](kanonak-protocol.kanonak-protocol-spec) — The Kanonak Protocol — an open protocol for defining, versioning, and sharing semantic ontologies across distributed publishers, with no central registry…
- [RFC 7493: The I-JSON Message Format](kanonak-protocol.ijson-rfc-7493) — A restricted profile of JSON for interoperability. Its section 2.2 says a receiver can't be expected to treat an integer of magnitude above 9007199254740991 as…
- [RFC 8785: JSON Canonicalization Scheme (JCS)](kanonak-protocol.rfc-8785-jcs) — A deterministic serialization of JSON data so that independent implementations produce byte-identical output suitable for hashing and signing. The canonical…
- [RFC 9535: JSONPath - Query Expressions for JSON](kanonak-protocol.jsonpath-rfc-9535) — Standardizes path expressions that select values within a JSON document. Kanonak's URI fragment grammar mirrors this dot-and- bracket addressing style for…

---

*Generated from kanonak.org/kanonak-protocol@4.15.0. Edit the package, not this page.*
