*Class*

# Static Page

A page whose content is authored directly rather than derived from other resources. Examples: about, privacy, documentation landing. Carries a title plus a markdown body. Inherits universal HTML / Markdown / JSON derivations from rdfs.Resource by default; publishers typically override the HTML binding to wrap in a site-styled layout transformation.

[Class](core-rdf.~Class)

- **Subclass Of:** [Page](site.~Page)

## Referenced by

### ← Domain

- [Body](site.body) — Page content as Markdown. The default universal HTML rendering emits this verbatim inside a paragraph; publisher layout transformations parse it as Markdown…
- [Title](site.title) — Human-readable page title. Renders as the page heading and HTML \<title\>.

---

*Generated from kanonak.org/site@1.2.0/StaticPage. Edit the package, not this page.*
