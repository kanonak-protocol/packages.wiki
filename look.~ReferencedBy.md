*Class*

# Referenced By

The inverse of ReferenceList — incoming references. Lists every resource in the catalog that points AT the page instance, rendered as a card grid (the resource's SemanticSvg, label, truncated comment). Useful for resources at the end of the graph that hold no outgoing properties of their own but are widely referenced — e.g. a Sector page listing the securities classified into it. \`via\` optionally restricts the scan to a single incoming property (only references made through that predicate count); without it, any incoming reference qualifies. Matching is version-agnostic and each referencing resource appears once, at its latest version.

[Class](core-rdf.~Class)

- **Subclass Of:** [Band](look.~Band)

## Referenced by

### ← Domain

- [Via](look.via) — For ReferencedBy: the single incoming property to scan for. Only resources that reference the page instance THROUGH this predicate are listed. When absent, any…

---

*Generated from kanonak.org/look@2.6.0/ReferencedBy. Edit the package, not this page.*
