*Class*

# Nav Link

A single entry in a publisher's navigation. References a target resource (typically a package or named resource); the rendered label comes from \`rdfs.label\` (on the NavLink itself if set, otherwise on the target). URL form is controlled by the \`look.urlForm\` annotation on the \`target\` property (default \`\*\`).

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Instances (3)

- [Look Conventions](kanonak-org.nav-look)
- [Ontology Conventions](kanonak-org.nav-ontology)
- [Protocol Spec](kanonak-org.nav-spec)

## Referenced by

### ← Domain

- [Target](look.target) — The resource this nav link points to. Range is rdfs.Resource — typically a Package (for \`/snapshot\`) or a named resource (for \`/snapshot/view\`). The rendered…

### ← Range

- [Links](look.links) — Optional list of additional links in the footer.
- [Nav](look.nav) — Ordered list of nav entries for a publisher's site chrome, shown on every page. Authored on the publisher's core-kanonak.Publisher resource (the single config…

---

*Generated from kanonak.org/look@2.6.0/NavLink. Edit the package, not this page.*
