*Datatype Property*

# Node Tier

Semantic-zoom tier each node tile renders at — "chip", "icon" (default), "card", or "full". Because a node tile is a responsive SemanticSvg, its rendered size selects the tier; this setting picks that size, so a diagram can show identity glyphs (icon) or richer cards/heroes per node. On a Facet it sizes the facet's nodes; on a Sequence it sizes the lifeline heads, and the column pitch follows. Overrides the participants' own class-level \`diagramTier\`; absent both, nodes render at icon.

[Datatype Property](core-owl.~DatatypeProperty)

- **Domain:** [Facet](look.~Facet), [Sequence](look.~Sequence)
- **Range:** [String](core-xsd.string)

---

*Generated from kanonak.org/look@2.6.0/nodeTier. Edit the package, not this page.*
