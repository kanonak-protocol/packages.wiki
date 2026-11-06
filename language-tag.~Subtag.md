*Class*

# Subtag

A registered BCP 47 subtag — a building block of a tag. The code is the subtag exactly as registered, including case (\`Hant\`, \`US\`).

[Class](core-rdf.~Class)

- **Subclass Of:** [Entry](code-lists.~Entry)

## Referenced by

### ← Domain

- [Added](language-tag.added) — The date the entry was added to the registry.
- [Deprecated On](language-tag.deprecatedOn) — The date the registry deprecated the entry. Accompanies owl.deprecated; the replacement, when the registry names one, is prov.supersededBy.

### ← Subclass Of

- [Extended Language Subtag](language-tag.~ExtlangSubtag) — An extended language subtag (\`yue\` after \`zh\`), always preceded by the primary language its prefix names. Every extlang is also registered as a primary…
- [Language Subtag](language-tag.~LanguageSubtag) — A primary language subtag (\`en\`, \`zh\`, \`cmn\`). A subtag, and also a complete tag on its own — the common case for tagging text.
- [Region Subtag](language-tag.~RegionSubtag) — A region subtag — a two-letter country code (\`US\`, \`GB\`) or a three-digit UN M.49 area code (\`001\` world, \`419\` Latin America).
- [Script Subtag](language-tag.~ScriptSubtag) — A script subtag (\`Latn\`, \`Hant\`, \`Cyrl\`), four letters, title case.
- [Variant Subtag](language-tag.~VariantSubtag) — A variant subtag (\`rozaj\`, \`1901\`, \`oxendict\`) qualifying a language or script — an orthography, a dialect, a transliteration. Its prefix names the tags it may…

---

*Generated from kanonak.org/language-tag@2.2.0/Subtag. Edit the package, not this page.*
