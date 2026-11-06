*Class*

# Import

A package import specification. An import is one of two things, chosen by \`mode\`: a DEPENDENCY (the default) — schema this document needs to mean anything (the classes its \`type\`s name, the properties it uses and their ranges, the \`subClassOf\` chain), which is fetched with the document, is part of its closure, and must not form a cycle — or a LINK — a package this document merely addresses resources in (an object-property value naming an entity there), which is dereferenced on demand, never enters the closure, is exempt from the cycle rule, and resolves version-agnostically unless pinned with \`=\`. A reference to a resource is not a dependency on its package; any graph with mutual references (spouse and spouse, part and whole) is representable only because the two are distinct.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Domain

- [Alias](core-kanonak.alias) — Optional namespace alias for the import
- [Match](core-kanonak.match) — Version match operator (\*, ~, ^, =)
- [Mode](core-kanonak.mode) — What the import is: \`dependency\` (the default when omitted) or \`link\`. A dependency is schema and is resolved, fetched and cycle-checked as part of this…
- [Package](core-kanonak.package) — The package being imported

### ← Range

- [Packages](core-kanonak.packages) — List of package imports from this publisher

---

*Generated from kanonak.org/core-kanonak@2.4.0/Import. Edit the package, not this page.*
