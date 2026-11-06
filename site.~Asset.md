*Class*

# Asset

Shared content — CSS, JS, SVG, an HTML fragment — referenced by multiple transformations so the publisher writes it once and inlines or links it from anywhere. Layout transformations read the \`content\` property via PropertyRead and emit the value into the output document (typically as a docast.RawBlock with the Asset's mediaType).

[Class](core-rdf.~Class)

- **Subclass Of:** [Resource](core-rdf.~Resource)

## Instances (1)

- [Look base stylesheet](look-styles.base-stylesheet) — Base CSS rules paired with LookRenderer's HTML emission — class names here are a contract with the renderer's \<header class="kan-hero"\>, \<nav…

## Referenced by

### ← Domain

- [Content](site.content) — The raw asset content. Authored as a literal string in the Kanonak YAML; layout transformations read it via PropertyRead and emit it into the output document.
- [Media Type](site.mediaType) — IANA media type of the asset content (e.g. text/css, text/javascript, image/svg+xml, text/html). Layout transformations dispatch on this when deciding how to…

---

*Generated from kanonak.org/site@1.2.0/Asset. Edit the package, not this page.*
