*Class*

# Entry

One coded entry of a code list. Every entry carries a code and a label; a retired entry carries owl.deprecated and, when the source names a replacement, prov.supersededBy. Each code list's own vocabulary subclasses Entry to add its domain-specific facts.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Domain

- [Code](code-lists.code) — The entry's code exactly as the source writes it — the BCP 47 tag, the SPDX licence identifier, the ISO 4217 currency code. The resource name is derived from…

### ← Subclass Of

- [Currency](currency.~Currency) — A currency (or fund) with an ISO 4217 code. The code is the alphabetic code (\`EUR\`); the label is the currency's name as the standard gives it.
- [Language Tag](language-tag.~LanguageTag) — A complete BCP 47 tag — something that can label text in a language. A primary language subtag alone (\`en\`), a grandfathered or redundant registered tag…
- [License](core-spdx.~License) — A licence on the SPDX License List. The code is the SPDX identifier exactly as SPDX writes it (\`Apache-2.0\`); the label is the licence's full name.
- [License Exception](core-spdx.~Exception) — A licence exception on the SPDX list — an additional permission that modifies a licence, combined with it by \`WITH\` in an SPDX expression (\`GPL-2.0-only WITH…
- [Media Type](media-type.~MediaType) — A registered IANA media type. The code is the full \`type/subtype\` name (\`image/svg+xml\`); the resource name derives from it with the separators folded to…
- [Subtag](language-tag.~Subtag) — A registered BCP 47 subtag — a building block of a tag. The code is the subtag exactly as registered, including case (\`Hant\`, \`US\`).

### ← Target Class

- [EntryShape](code-lists.~EntryShape)

---

*Generated from kanonak.org/code-lists@1.3.0/Entry. Edit the package, not this page.*
