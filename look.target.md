*Object Property*

# Target

The resource this nav link points to. Range is rdfs.Resource — typically a Package (for \`/snapshot\`) or a named resource (for \`/snapshot/view\`). The rendered label comes from the target's own \`rdfs.label\`. URL form is controlled by the property-level \`look.urlForm\` annotation: \`\*\` means strip the version from the rendered URL so the link always points to the latest version.

[Object Property](core-owl.~ObjectProperty)

- **Domain:** [Nav Link](look.~NavLink)
- **Range:** [Resource](core-rdf.~Resource)
- **URL Form:** \*

---

*Generated from kanonak.org/look@2.6.0/target. Edit the package, not this page.*
