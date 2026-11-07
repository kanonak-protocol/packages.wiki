*Class*

# Sequence

A sequence diagram whose ORDER comes from prose and whose EDGES come from the graph. \`source\` names a Markdown-ranged property on the page instance; every \[<!-- -->\[reference\]\] in that prose, in document order, supplies the participants (the lifelines) and the order of interaction. Between each consecutive pair of referenced resources, every \`connectors\` entry whose relation actually holds in the graph between them is drawn as a message — its direction taken from the triple, never from the sentence, so passive voice cannot mislead. A \[<!-- -->\[reference\]\] to a connector's relation placed between two participant references selects that edge for that pair alone. References that connect to nothing become no lifeline; the graph is the filter. Participants render as their own identity tiles, and both lifeline and message labels resolve through the display lens, so a class-level displayLabel applies. Lifeline heads size by \`nodeTier\` on the band, else by the participants' class-level \`diagramTier\`, else icon. The prose is the annotation — render it alongside with a Markdown band over the same property, and the narrative and the diagram cannot drift; \`kanonak validate\` reports where they do.

[Class](core-rdf.~Class)

- **Subclass Of:** [Band](look.~Band)

## Referenced by

### ← Domain

- [Connectors](look.connectors) — The ordered list of Connector specs naming which object properties count as messages. This is an overlay: the domain ontology declares nothing about sequences;…
- [Node Tier](look.nodeTier) — Semantic-zoom tier each node tile renders at — "chip", "icon" (default), "card", or "full". Because a node tile is a responsive SemanticSvg, its rendered size…
- [Numbered](look.numbered) — When true, each message carries its ordinal, so prose and diagram can be cross-referenced by number.
- [Participants](look.participants) — Optional explicit ordering of the lifelines, left to right. By default participants appear in order of first mention in the prose, which is usually right;…

---

*Generated from kanonak.org/look@2.6.0/Sequence. Edit the package, not this page.*
