*Class*

# Hero

Page header band. Renders a title (typically the resource's rdfs.label), optionally preceded by an eyebrow tag (rdf:type or similar), followed by a subtitle paragraph (rdfs.comment) and type badges. The title, eyebrow, subtitle, and badges fields each reference a property whose value is read from the input resource.

[Class](core-rdf.~Class)

- **Subclass Of:** [Band](look.~Band)

## Referenced by

### ← Domain

- [Avatar](look.avatar) — For Hero: like \`icon\`, but a larger, card-styled profile picture of the resource's own SemanticSvg (rendered at its card tier) beside the title block — a…
- [Badges Property](look.badges) — Optional property whose value is a list of type references to render as clickable badges with tooltips. urlForm is "\*" so badges always link to the latest…
- [Eyebrow Property](look.eyebrow) — Optional property whose value supplies the small uppercase text above the title. Typically \`rdf:type\`.
- [Icon](look.icon) — For Hero: when true, the resource's own chip-tier SemanticSvg is shown as a small glyph beside the title block, so the identity icon and the heading (eyebrow /…
- [Subtitle Property](look.subtitle) — Optional property whose value supplies a subtitle paragraph below the title. Typically \`rdfs.comment\`.
- [Title Property](look.title) — Property whose value supplies the Hero's headline text. Typically \`rdfs.label\`. The renderer reads input\[title\] and emits the value.

---

*Generated from kanonak.org/look@2.6.0/Hero. Edit the package, not this page.*
