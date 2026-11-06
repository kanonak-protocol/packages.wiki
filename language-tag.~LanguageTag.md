*Class*

# Language Tag

A complete BCP 47 tag — something that can label text in a language. A primary language subtag alone (\`en\`), a grandfathered or redundant registered tag (\`i-klingon\`, \`zh-Hant\`), or a tag composed from registry subtags in a consumer's own package (\`zh-Hant-TW\`). The code is the tag string.

[Class](core-rdf.~Class)

- **Subclass Of:** [Entry](code-lists.~Entry)

## Referenced by

### ← Domain

- [Added](language-tag.added) — The date the entry was added to the registry.
- [Deprecated On](language-tag.deprecatedOn) — The date the registry deprecated the entry. Accompanies owl.deprecated; the replacement, when the registry names one, is prov.supersededBy.
- [Extended Language](language-tag.extlang) — The extended language subtag of a composed tag, if any.
- [Primary Language](language-tag.primaryLanguage) — The primary language subtag a composed tag starts with.
- [Region](language-tag.region) — The region subtag of a composed tag, if any.
- [Script](language-tag.script) — The script subtag of a composed tag, if any.
- [Variants](language-tag.variants) — The variant subtags of a composed tag, in order.

### ← Range

- [Language](language-tag.language) — The language a language string's text is in: a registered tag, linked from the \`language-tags\` code list, or a tag composed in the document's own package.

### ← Subclass Of

- [Grandfathered Tag](language-tag.~GrandfatheredTag) — A whole tag registered under RFC 1766 or RFC 3066 before the current grammar (\`i-klingon\`, \`art-lojban\`). Most are deprecated in favour of a tag the grammar…
- [Language Subtag](language-tag.~LanguageSubtag) — A primary language subtag (\`en\`, \`zh\`, \`cmn\`). A subtag, and also a complete tag on its own — the common case for tagging text.
- [Redundant Tag](language-tag.~RedundantTag) — A whole tag registered under earlier rules that the current grammar can compose from subtags (\`zh-Hant\`, \`sgn-BE-FR\`). Kept as a registered entry for…

---

*Generated from kanonak.org/language-tag@2.2.0/LanguageTag. Edit the package, not this page.*
