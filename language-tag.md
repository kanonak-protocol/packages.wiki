# Language Tag

The vocabulary for BCP 47 language tags and the subtags they are built from — the schema behind the generated \`language-tags\` code list. A LanguageTag is a complete tag that can label text in a language; a Subtag is a registered building block (a script, a region, a variant). A primary language subtag is both.

BCP 47 identifies a language with a *tag* such as `en`, `zh-Hant` or `sl-rozaj`, composed from registered *subtags*: a primary language, optionally an extended language, a script, a region and variants. The IANA Language Subtag Registry is the source of truth for the subtags and for a small set of whole tags registered before the grammar settled (grandfathered) or registered redundantly. The `language-tags` package at `codes.kanonak.org` is that registry projected into Kanonak by its producer; this package is the schema the projection is typed with.

The two classes to know are [Language Tag](language-tag.~LanguageTag) — anything that can stand as a complete tag, and therefore anything a language-tagged string may point at — and [Subtag](language-tag.~Subtag) — a registered component. A [Language Subtag](language-tag.~LanguageSubtag) is both, so `en` alone is a valid tag. A [Script Subtag](language-tag.~ScriptSubtag) such as `Hant`, a [Region Subtag](language-tag.~RegionSubtag) such as `US` or `001`, an [Extended Language Subtag](language-tag.~ExtlangSubtag) and a [Variant Subtag](language-tag.~VariantSubtag) are components only. [Grandfathered Tag](language-tag.~GrandfatheredTag) and [Redundant Tag](language-tag.~RedundantTag) are the registry's whole-tag entries. Because the registry holds subtags, not the tags people compose from them, a document that needs `zh-Hant-TW` declares it in its own package as a LanguageTag composed via [Primary Language](language-tag.primaryLanguage), [Script](language-tag.script) and [Region](language-tag.region) from the registry's entries — the composition is validated, and the registry stays a finite list.

Lifecycle follows the code-lists floor: a retired entry carries `owl.deprecated` and [Deprecated On](language-tag.deprecatedOn), and the registry's preferred value becomes `prov.supersededBy` on the entry — so a validator can say "`iw` is deprecated; use `he`" with a real reference, not a string.

A language string, text in a language, is an `rdfs.langString` value with two fields: [Lexical Form](language-tag.lexicalForm), the text, and [Language](language-tag.language), the tag it is in. It is written as an embedded value, as in `{ type: rdfs.langString, lexicalForm: Albert Einstein, language: lang.en }` under `rdfs.label`, and without the `type` under a property whose range is `rdfs.langString`. The tag is a reference, linked from the `language-tags` code list, so an unregistered tag fails to resolve and a deprecated one names its replacement. [Language String Shape](language-tag.~LangStringShape) requires exactly one of each field.

- [Added](language-tag.added) — The date the entry was added to the registry.
- [Collection](language-tag.~Collection) — A code for a group of languages that is not itself a language (\`gem\` Germanic).
- [Deprecated On](language-tag.deprecatedOn) — The date the registry deprecated the entry. Accompanies owl.deprecated; the replacement, when the registry names one, is prov.supersededBy.
- [Extended Language](language-tag.extlang) — The extended language subtag of a composed tag, if any.
- [Extended Language Subtag](language-tag.~ExtlangSubtag) — An extended language subtag (\`yue\` after \`zh\`), always preceded by the primary language its prefix names. Every extlang is also registered as a primary…
- [Grandfathered Tag](language-tag.~GrandfatheredTag) — A whole tag registered under RFC 1766 or RFC 3066 before the current grammar (\`i-klingon\`, \`art-lojban\`). Most are deprecated in favour of a tag the grammar…
- [Language](language-tag.language) — The language a language string's text is in: a registered tag, linked from the \`language-tags\` code list, or a tag composed in the document's own package.
- [Language String Shape](language-tag.~LangStringShape) — A language string has exactly one text and exactly one language.
- [Language Subtag](language-tag.~LanguageSubtag) — A primary language subtag (\`en\`, \`zh\`, \`cmn\`). A subtag, and also a complete tag on its own — the common case for tagging text.
- [Language Tag](language-tag.~LanguageTag) — A complete BCP 47 tag — something that can label text in a language. A primary language subtag alone (\`en\`), a grandfathered or redundant registered tag…
- [Lexical Form](language-tag.lexicalForm) — The text of a language string, in the language its \`language\` names. Normalized to Unicode NFC in the canonical form, as every string is.
- [Macrolanguage](language-tag.~Macrolanguage) — A language code that covers several closely related individual languages (\`zh\`, \`ar\`).
- [Macrolanguage](language-tag.macrolanguage) — The macrolanguage this individual language belongs to (\`zh\` for \`cmn\`).
- [Prefix](language-tag.prefix) — A tag this subtag is registered to follow (\`de\` for the variant \`1901\`, \`sl-rozaj\` for \`njiva\`). A pattern over tags, so a string rather than a reference; a…
- [Primary Language](language-tag.primaryLanguage) — The primary language subtag a composed tag starts with.
- [Private Use](language-tag.~PrivateUse) — A code reserved for private agreement between parties.
- [Redundant Tag](language-tag.~RedundantTag) — A whole tag registered under earlier rules that the current grammar can compose from subtags (\`zh-Hant\`, \`sgn-BE-FR\`). Kept as a registered entry for…
- [Region](language-tag.region) — The region subtag of a composed tag, if any.
- [Region Subtag](language-tag.~RegionSubtag) — A region subtag — a two-letter country code (\`US\`, \`GB\`) or a three-digit UN M.49 area code (\`001\` world, \`419\` Latin America).
- [Scope](language-tag.scope) — The registry scope of a language subtag that is not an individual language.
- [Script](language-tag.script) — The script subtag of a composed tag, if any.
- [Script Subtag](language-tag.~ScriptSubtag) — A script subtag (\`Latn\`, \`Hant\`, \`Cyrl\`), four letters, title case.
- [Special](language-tag.~Special) — A special-purpose code — multiple languages, undetermined, no linguistic content, uncoded.
- [Subtag](language-tag.~Subtag) — A registered BCP 47 subtag — a building block of a tag. The code is the subtag exactly as registered, including case (\`Hant\`, \`US\`).
- [Subtag Scope](language-tag.~SubtagScope) — The registry's scope of a language subtag when it is not an individual language: a macrolanguage, a collection of languages, a special code (\`mul\`, \`und\`,…
- [Suppress Script](language-tag.suppressScript) — The script that is implied and should not be written for this language (\`Latn\` for \`en\`), per the registry.
- [Variant Subtag](language-tag.~VariantSubtag) — A variant subtag (\`rozaj\`, \`1901\`, \`oxendict\`) qualifying a language or script — an orthography, a dialect, a transliteration. Its prefix names the tags it may…
- [Variants](language-tag.variants) — The variant subtags of a composed tag, in order.

---

*Generated from kanonak.org/language-tag@2.2.0. Edit the package, not this page.*
