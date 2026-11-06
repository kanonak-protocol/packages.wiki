*Object Property*

# Semantic SVG

The class-level or instance-level SemanticSvg declaration. Renderers asking for a resource's SVG walk the type cascade looking for this property, and the closest declaration wins (instance-replace semantics — same as derivation.look). The default declared on rdfs.Resource in this package provides a first-letter glyph fallback so every resource has a sane SVG even when its class declares nothing.

[Object Property](core-owl.~ObjectProperty)

- **Domain:** [Resource](core-rdf.~Resource)
- **Range:** [Semantic SVG](look.~SemanticSvg)

---

*Generated from kanonak.org/look@2.6.0/semanticSvg. Edit the package, not this page.*
