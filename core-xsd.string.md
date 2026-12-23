*Datatype*

# String

The string datatype represents character strings in XML

[Datatype](core-rdf.~Datatype)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Datatype

- [CodeListShape](code-lists.~CodeListShape)
- [ConstantShape](wire-form.~ConstantShape)
- [EntryShape](code-lists.~EntryShape)
- [FieldShape](wire-form.~FieldShape)
- [Language String Shape](language-tag.~LangStringShape) — A language string has exactly one text and exactly one language.
- [VariantShape](wire-form.~VariantShape)

### ← Range

- [Accent](look-tokens.accent) — Primary accent color used for links, badges, type chips, and emphasis. The single most important token to override per class to give a publisher's site visual…
- [Accent Hover](look-tokens.accent-hover) — Hover state for accent-colored interactive elements. CSS color.
- [Alias](core-kanonak.alias) — Optional namespace alias for the import
- [Alpha Path](look.alphaPath) — \`/\`-separated path resolving to the Beta distribution's alpha (α) shape parameter, e.g. "wv.confidence/est.betaAlpha".
- [Alternative Label](code-lists.altLabel) — An alternative name for the entry beyond its rdfs.label — a source often lists several ("Spanish" and "Castilian"). The first source description becomes the…
- [Backend URI](transformations.backendUri) — Stable string identifier the runner uses to look up the backend implementation. NOT a Kanonak URI — backends are TS code, not ontology entities.
- [Background](look-tokens.bg) — Primary page background color. Expected value is a CSS color.
- [Badge Background](look-tokens.badge-bg) — Background color for type badges and chips. CSS color (typically translucent).
- [Badge Foreground](look-tokens.badge-fg) — Text color for type badges and chips. CSS color.
- [Badge Label](document-ast.badgeLabel) — Required visible text for the badge. Backends render it inside the chip / link.
- [Badge Path](look.badgePath) — Optional \`/\`-separated path resolved on each referenced resource to a short badge value shown on its detail row (e.g. "wv.evidenceStrength"). Only used when…
- [Badge Tooltip](document-ast.badgeTooltip) — Optional hover-text for the badge. HTML backends emit as \`title=\` on the chip; Markdown backends emit as the link-title slot. Conventionally populated with the…
- [Beta Path](look.betaPath) — \`/\`-separated path resolving to the Beta distribution's beta (β) shape parameter, e.g. "wv.confidence/est.betaBeta".
- [Body](site.body) — Page content as Markdown. The default universal HTML rendering emits this verbatim inside a paragraph; publisher layout transformations parse it as Markdown…
- [Body Font](look-tokens.font-body) — Default font stack for body text. CSS font-family value.
- [Body Line Height](look-tokens.line-height-body) — Default line-height for body text. Unitless number expressed as string.
- [Border](look-tokens.border) — Default border color for cards, dividers, and outlines. CSS color.
- [Border Radius](look-tokens.radius) — Default border-radius for cards, buttons, and inputs. CSS length.
- [Card Background](look-tokens.bg-card) — Background color for cards, panels, and grouped content. CSS color.
- [Code](code-lists.code) — The entry's code exactly as the source writes it — the BCP 47 tag, the SPDX licence identifier, the ISO 4217 currency code. The resource name is derived from…
- [Constant Name](wire-form.constantName) — The constant's logical name (lowerCamelCase; rendered per language idiom).
- [Content](site.content) — The raw asset content. Authored as a literal string in the Kanonak YAML; layout transformations read it via PropertyRead and emit it into the output document.
- [Content Hash](core-kanonak.contentHash) — The content-addressed identity of this EphemeralPackage — the SHA-256 (prefixed \`sha256:\`) of its body in canonical form. Recorded as a property rather than…
- [Created Date](protocols.createdDate) — ISO date (yyyy-mm-dd) on which the protocol was first published
- [Currency Code](transformations.currencyCode) — ISO 4217 code selecting the symbol for the \`currency\` style (USD, EUR, GBP, JPY). Defaults to USD. Ignored by every other style.
- [Date Format](transformations.dateFormat) — Named output format. Supported values: - \`iso-date\` → 2024-01-15 - \`iso-datetime\` → 2024-01-15T08:30:00Z - \`short-date\` → Jan 15 - \`long-date\`…
- [Decided Date](provenance.decidedDate) — ISO date (yyyy-mm-dd) on which the decision was taken.
- [Description](protocols.description) — Explanation of what the example demonstrates
- [Diagram Tier](look.diagramTier) — Declared ON A CLASS — the semantic-zoom tier ("chip"/"icon"/"card"/"full") its instances render at when they appear as NODES in a tile-based diagram (cluster /…
- [Dim Text](look-tokens.text-dim) — Secondary text color — descriptions, captions, dim labels. CSS color.
- [Direction](look.direction) — "ascending" or "descending". Defaults to "ascending".
- [Display Font](look-tokens.font-display) — Font stack for headings and large text. CSS font-family value.
- [Edge Label](look.edgeLabel) — Static text drawn on each of the facet's edges (connector / DAG) to say WHAT the relationship is. Overrides \`labelEdges\`.
- [Edge Value](look.edgeValue) — Optional \`/\`-path resolved PER EDGE to a dynamic value shown on that edge (e.g. "weight" → the actual weight on each "weighs on" relationship). Appended to…
- [Element Var](transformations.elementVar) — Name of the variable bound to the current element inside \`step\`. Required.
- [Elevated Background](look-tokens.bg-elev) — Background for elements raised above bg-card (nested cards, modals, tooltips). CSS color.
- [Faint Text](look-tokens.text-faint) — Tertiary text color — metadata, footers, low-emphasis content. CSS color.
- [Field Name](wire-form.fieldName) — The generated accessor's logical name (lowerCamelCase). Each language port renders it per idiom — the name, like everything else here, is authored once.
- [Figure Title](look.figureTitle) — Optional caption shown with the diagram. Placed above the figure by default, or below it when \`titlePosition\` is "bottom".
- [File Extension](formats.fileExtension) — Conventional file extension including the leading dot (e.g. \`.html\`, \`.ts\`). Optional — some formats are embedded rather than persisted as files.
- [First Var](transformations.firstVar) — Name of the variable bound to the first (earlier) element of each consecutive pair inside \`pairBody\`. Required.
- [Flags](core-shacl.flags) — Optional regular-expression flags applied to pattern (e.g. "i").
- [From Key](transformations.fromKey) — The original key as it appears in the AST.
- [Heading](look.heading) — The literal section name shown by a SectionHeading band.
- [Heading Line Height](look-tokens.line-height-heading) — Default line-height for headings. Unitless number expressed as string.
- [Hue By](look.hueBy) — For the metric-series bands: an optional \`/\`-separated path from each tracked sub-resource to a numeric hue (0..360) used to theme that series. When absent or…
- [Invocation Id](core-kanonak.id) — Optional per-invocation identifier, distinct from the content hash that forms the package's identity. Two identical computations share a content hash but are…
- [Key](document-ast.key) — The string key of a StructuredEntry.
- [Label Path](look.labelPath) — Optional \`/\`-separated path used to render each referenced resource's display text (instead of its rdfs.label) in a ReferenceList. Switches the band from…
- [Lane By](look.laneBy) — Optional \`/\`-separated path resolved on each plotted resource to a category value; the TimePlot splits points into one lane per distinct value and colors them…
- [Language](code-grammars.language) — The fence info string this grammar highlights, e.g. "yaml" for a \`\`\`yaml block. Matched verbatim against the fence's first word.
- [Layer Name](protocols.layerName) — The human-readable name of a protocol layer in the agentic stack
- [Let Name](transformations.letName) — The variable name to bind. Required. Subsequent VarRef expressions inside \`letBody\` with this name resolve to the bound value.
- [Lexical Form](language-tag.lexicalForm) — The text of a language string, in the language its \`language\` names. Normalized to Unicode NFC in the canonical form, as every string is.
- [Line Style](look.lineStyle) — The visual kind of the edge, shared across every diagram that draws edges so one vocabulary serves them all. Supported values: - \`solid\` — solid line,…
- [Link Label](document-ast.linkLabel) — Optional display text for the link. When absent, backends fall back to a label derived from the target's \`rdfs.label\`, \`rdfs.comment\`, or local name —…
- [Link Tooltip](document-ast.linkTooltip) — Optional hover-text for the link. HTML backends emit this as the anchor's \`title=\` attribute; Markdown backends emit it as the optional title slot of the link…
- [Loop Var](transformations.loopVar) — Name under which each element of \`source\` is bound while the body expression evaluates. Local to the iterating expression — does not leak into surrounding…
- [Lower Path](look.lowerPath) — Optional \`/\`-separated path (same syntax as metricPath) to a per-point lower bound. When both lowerPath and upperPath resolve, the trajectory chart draws a…
- [Map Path](look.mapPath) — A \`/\`-separated path resolving to the numeric value on each node, e.g. "wv.confidence/est.estimateMean" — the same path syntax as a Distribution's metricPath.…
- [Match](core-kanonak.match) — Version match operator (\*, ~, ^, =)
- [Media Type](formats.mediaType) — IANA media type for this format (e.g. \`text/html\`, \`application/json\`). Used by runtimes to set Content-Type headers and by file-system consumers to choose…
- [Media Type](site.mediaType) — IANA media type of the asset content (e.g. text/css, text/javascript, image/svg+xml, text/html). Layout transformations dispatch on this when deciding how to…
- [Message](core-shacl.message) — Human-readable text used as the validation error when a constraint on this shape is violated. Emitted into generated validators.
- [Metadata Keys](transformations.metadataKeys) — Optional include-list of metadata entry keys to emit, in order. Keys outside this list are skipped. Multi-valued; if absent, the backend emits all metadata…
- [Metric Path](look.metricPath) — For the metric-series bands: a \`/\`-separated path resolved from each tracked sub-resource to the numeric value plotted. Each step matches a statement by…
- [MIME Type](document-ast.mimeType) — The canonical IANA MIME type string for this MediaType instance (e.g. "text/markdown", "text/html", "application/json"). Useful for interop with systems that…
- [Mode](core-kanonak.mode) — What the import is: \`dependency\` (the default when omitted) or \`link\`. A dependency is schema and is resolved, fetched and cycle-checked as part of this…
- [Monospace Font](look-tokens.font-mono) — Font stack for code, technical labels, and URI displays. CSS font-family value.
- [Name](transformations.name) — Local name of the referenced transformation within its package.
- [Name](core-spdx.name) — Full human-readable license name.
- [Node Note](look.nodeNote) — Optional \`/\`-path resolved on each node to a value shown as small secondary text beside the node label (e.g. "weight" or a short description) — extra…
- [Node Tier](look.nodeTier) — Semantic-zoom tier each node tile renders at — "chip", "icon" (default), "card", or "full". Because a node tile is a responsive SemanticSvg, its rendered size…
- [Note](look.note) — An optional one-line description shown under a SectionHeading.
- [Number Style](transformations.numberStyle) — The presentation style. Orthogonal to fractionDigits, so any style composes with any precision rather than needing one named format per pair. Supported values:…
- [Numeric Code](currency.numericCode) — The three-digit ISO 4217 numeric code, kept as written (\`008\` for the lek).
- [Output Path](site.outputPath) — Relative path where the materialized artifact should be written by \`kanonak site build\`, e.g. \`about/index.html\` or \`snapshot@1.0.4/view.html\`. Resolved…
- [Package](transformations.package) — Package name segment (e.g. \`universal-derivations\`).
- [Pattern](transformations.pattern) — The regular expression, as data rather than an expression, so a rule's pattern is fixed at authoring time and validated with the document. Flags are written as…
- [Pattern](core-shacl.pattern) — A regular expression every value of the property must match.
- [Pattern](code-grammars.pattern) — A JavaScript-flavored regular expression, applied anchored (sticky) at the current scan position. Plain data, not a Kanonak reference.
- [Placement](look.placement) — Float placement for ANY visual band: "floatLeft" or "floatRight" pulls the band out of the vertical flow so the following band's prose wraps around it…
- [Prefix](language-tag.prefix) — A tag this subtag is registered to follow (\`de\` for the variant \`1901\`, \`sl-rozaj\` for \`njiva\`). A pattern over tags, so a string rather than a reference; a…
- [Producer](code-lists.producer) — The name of the producer plugin that projected this list, as registered in the producers workspace of the code-lists repository.
- [Property Key](document-ast.propertyKey) — The string key (label) of a PropertyEntry. Rendered as \`\<dt\>\` in HTML, bold prefix in Markdown.
- [Property Tooltip](document-ast.propertyTooltip) — Optional hover-text for the property key — displayed on the \`\<dt\>\` in HTML backends. Conventionally populated by the universal renderer with the predicate's…
- [Publisher](transformations.publisher) — Publisher segment of the referenced transformation's URI (e.g. \`kanonak.org\`).
- [Query](search.query) — The keyword(s) the user searched for.
- [Rationale](protocols.rationale) — The reasoning behind the rule
- [Raw Content](document-ast.rawContent) — The raw, pre-formatted content string of a RawBlock. Interpreted by backends according to the sibling \`mediaType\` property.
- [Result Message](core-shacl.resultMessage) — Human-readable description of the finding — the PropertyShape's message when it declares one, else evaluator-generated text. Mirrors sh:resultMessage.
- [Scope Sources](site.scopeSources) — Package URIs whose instances participate in the aggregation. Each entry is a string of the form \`publisher/package\[@version\]\`. The literal string…
- [Second Var](transformations.secondVar) — Name of the variable bound to the second (later) element of each consecutive pair inside \`pairBody\`. Required.
- [Separator](transformations.separator)
- [Size](look.size) — For Figure: how large to render the embedded SemanticSvg — "small", "medium", or "large". Because the SemanticSvg is responsive, the width also selects which…
- [Small Border Radius](look-tokens.radius-sm) — Smaller border-radius for badges, chips, and inline pills. CSS length.
- [Soft Border](look-tokens.border-soft) — Subtle border color for low-contrast separation. CSS color.
- [Source Date](provenance.sourceDate) — ISO date (yyyy-mm-dd) on which the source was published or last relevant.
- [Source Digest](code-lists.sourceDigest) — The digest of the exact source bytes the entries were projected from, in the same \`sha256:\` form the lock file uses, so the projection can be verified and…
- [Source URL](provenance.sourceUrl) — The canonical external URL where the source can be read. External links belong here; \[<!-- -->\[reference\]\] placeholders in prose resolve only Kanonak resources and…
- [Source Version](code-lists.sourceVersion) — The source's own version marker, verbatim — a registry file date, a list version number. The package version is derived from the first source's publication…
- [Spacing Unit](look-tokens.spacing-unit) — Base spacing increment. Layouts derive larger spaces as multiples of this. CSS length.
- [SPDX Identifier](core-spdx.spdxId) — Standard SPDX license identifier (e.g., "MIT", "Apache-2.0"). Optional - only applicable for licenses listed at https://spdx.org/licenses/.
- [Specification URL](protocols.specificationUrl) — A URL pointing to the canonical specification for the protocol
- [Stat Label](look.statLabel) — The displayed key for a Stat cell (e.g. "μ", "95% CI low").
- [Stat Path](look.statPath) — The \`/\`-separated path (same DSL as metricPath) resolved against the page instance to produce this stat's value. Reaches into embeddeds — e.g.…
- [State Var](transformations.stateVar) — Name of the variable bound to the running accumulator inside \`step\`. Initially holds \`initialState\`; after each step it holds the previous step's result.…
- [Steward Name](protocols.stewardName) — The human-readable name of a steward organization
- [Steward URL](protocols.stewardUrl) — The primary public URL for a steward organization
- [String Literal Value](transformations.stringLiteral)
- [String Value](document-ast.stringValue) — The raw unescaped characters of a StringScalar. Backends apply per-EscapeHint escaping at serialization time.
- [Summary](protocols.summary) — Brief description of what this convention covers
- [Table Column Labels](document-ast.tableColumnLabels) — Ordered list of column header strings. The number of entries sets the table's column count.
- [Text](look.text) — Literal footer text (license info, copyright). One of the few places in the look vocabulary where a literal string is appropriate — there's no canonical…
- [Text](document-ast.text) — The raw character data of a Text inline.
- [Text](look-tokens.text) — Primary text color. CSS color.
- [Text](protocols.text) — The normative text of the rule
- [Tier Card SVG](look.tierCard) — Raw SVG fragment for 160-400px renders — ResourceGrid card thumbnails. Same placeholder + CSS-variable rules as tierChip.
- [Tier Chip SVG](look.tierChip) — Raw SVG fragment shown when the resource's SVG is rendered at \<60px wide — favicon, tree node, breadcrumb dot. Placed inside the \`\<g class="tier-chip"\>\` group.…
- [Tier Full SVG](look.tierFull) — Raw SVG fragment for \>=400px renders — hero figures, embed cards. Same placeholder + CSS-variable rules as tierChip.
- [Tier Icon SVG](look.tierIcon) — Raw SVG fragment for 60-160px renders — sidebar tiles, hover previews. Same placeholder + CSS-variable rules as tierChip.
- [Title](site.title) — Human-readable page title. Renders as the page heading and HTML \<title\>.
- [Title Position](look.titlePosition) — Where the \`figureTitle\` sits relative to the figure — "top" (default) or "bottom" (caption style).
- [To](look.to) — The visual variable the scaled value maps to: "thickness" (connector edge stroke width) or "opacity" (node/edge alpha).
- [To Key](transformations.toKey) — The key to emit in serialized output.
- [Upper Path](look.upperPath) — Optional \`/\`-separated path to a per-point upper bound, paired with lowerPath to shade an envelope on the trajectory chart. Example:…
- [URL](link.url) — The destination the link points to. An external URL lives here; never inside a \[<!-- -->\[reference\]\] placeholder, which resolves only Kanonak resources.
- [URL Form](look.urlForm) — Operator controlling how this property's reference values render as URLs. Four valid values, matching Kanonak's version-compatibility operators: - "\*" : any…
- [Value](protocols.value) — A short, exact LITERAL demonstrated by the example — a single snippet kept verbatim and machine-readable (extractable, testable). Rendered as plain…
- [Value Label](look.valueLabel) — Optional short prefix shown before each series' value in the trajectory chart legend (e.g. "μ" to render "μ=0.74"). Domain-specific framing the publisher…
- [Var Name](transformations.varName)
- [Variant Name](wire-form.variantName) — The generated variant's logical name (lowerCamelCase).
- [Version](transformations.version) — Pinned semantic version, formatted \`M.m.p\` (e.g. \`1.0.0\`). Required — versionless references are intentionally not supported here.
- [Version](core-kanonak.version) — The semantic version of a package or import constraint. Used on Package and Import instances. No \`domain\` is asserted (see \`publisher\` for the rationale).
- [Version Info](core-owl.versionInfo) — Provides version information for an ontology or resource
- [Width](look.width) — Width of a floated band as a CSS length, e.g. "42%" or "320px". Defaults to 42% when omitted. Has no effect unless \`placement\` floats the band.
- [Window Var](transformations.windowVar) — Name of the variable bound to each window inside \`windowBody\`. The bound value is a list of exactly \`windowSize\` elements from the source, in source order.…
- [Withdrawn On](currency.withdrawnOn) — When the currency was withdrawn, as the standard writes it — usually a year and month (\`2002-02\`), sometimes a year or a range. Accompanies owl.deprecated.

### ← Subclass Of

- [Substitutable String](core-prose.~SubstitutableString) — A string that may embed \[<!-- -->\[reference\]\] placeholders. Each placeholder names a Kanonak resource resolved through the containing document's import closure - bare…

---

*Generated from kanonak.org/core-xsd@1.3.0/string. Edit the package, not this page.*
