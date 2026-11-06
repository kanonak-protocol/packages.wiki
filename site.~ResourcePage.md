*Class*

# Resource Page

A page that publishes an existing resource (declared elsewhere) at a specific output path. Use when the resource itself is the page content but its publication path is publisher curation — e.g. publishing each \`snapshot.Snapshot\` instance at \`/snapshot@\<version\>/view.html\`. The page's content is produced via the polymorphic derivation walk on the referenced resource.

[Class](core-rdf.~Class)

- **Subclass Of:** [Page](site.~Page)

## Referenced by

### ← Domain

- [Page Of](site.pageOf) — The resource whose materialized artifact should be published at the page's outputPath. The site builder runs the polymorphic derivation walk on this resource…

---

*Generated from kanonak.org/site@1.2.0/ResourcePage. Edit the package, not this page.*
