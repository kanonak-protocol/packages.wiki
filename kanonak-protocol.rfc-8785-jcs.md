*Standard*

# RFC 8785: JSON Canonicalization Scheme (JCS)

A deterministic serialization of JSON data so that independent implementations produce byte-identical output suitable for hashing and signing. The canonical structural hash adopts this approach but applies it over the parsed Kanonak object model rather than over JSON text, so identity survives a round-trip through YAML, DynamoDB rows, or other serializations.

[Standard](provenance.~Standard)

- **Source URL:** https://www.rfc-editor.org/rfc/rfc8785
- **Source Date:** 2020-06-01

---

*Generated from kanonak.org/kanonak-protocol@4.15.0/rfc-8785-jcs. Edit the package, not this page.*
