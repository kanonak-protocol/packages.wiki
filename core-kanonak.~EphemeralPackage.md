*Class*

# Ephemeral Package

A just-in-time, content-addressed Package that carries the output of a computation (a materialized view, a query result, an agent invocation payload) rather than authored, versioned content. The representation layer for passing information between systems that speak the Kanonak Protocol. Three traits distinguish it from an ordinary Package: it is produced per-invocation (run the operation twice and you get two of them); it is versionless (semver is meaningless for an artifact with no lineage — its identity is the content hash of its body, not a declared version); and it holds references to stable resources by URI rather than copies of them, so the data that matters lives in what it points at. It is a dependency-graph leaf: nothing imports it and it is never fed to version resolution. The package itself is the ephemeral container; the resources inside it are the response, stated directly in the shape the request asked for, with the package's own import closure making that shape self-describing to any receiver.

[Class](core-rdf.~Class)

- **Subclass Of:** [Package](core-kanonak.~Package)

## Referenced by

### ← Domain

- [Content Hash](core-kanonak.contentHash) — The content-addressed identity of this EphemeralPackage — the SHA-256 (prefixed \`sha256:\`) of its body in canonical form. Recorded as a property rather than…
- [Expires At](core-kanonak.expiresAt) — The instant after which this EphemeralPackage's contents should no longer be relied upon — an advisory cache horizon for a snapshot response, or a hard…
- [Invocation Id](core-kanonak.id) — Optional per-invocation identifier, distinct from the content hash that forms the package's identity. Two identical computations share a content hash but are…
- [Resolved At](core-kanonak.resolvedAt) — The instant this EphemeralPackage was materialized — when the computation that produced it ran. Provenance for a per-invocation artifact whose content hash…

---

*Generated from kanonak.org/core-kanonak@2.4.0/EphemeralPackage. Edit the package, not this page.*
