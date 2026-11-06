*Datatype*

# Lang String

The datatype of language-tagged strings. Every plain literal that carries a language tag (e.g. \`"hello"@en\`) has this datatype. Mirrors \`rdf:langString\`.

[Datatype](core-rdf.~Datatype)

<!-- LookRenderer.Details: no properties -->

## Referenced by

### ← Domain

- [Language](language-tag.language) — The language a language string's text is in: a registered tag, linked from the \`language-tags\` code list, or a tag composed in the document's own package.
- [Lexical Form](language-tag.lexicalForm) — The text of a language string, in the language its \`language\` names. Normalized to Unicode NFC in the canonical form, as every string is.

### ← Target Class

- [Language String Shape](language-tag.~LangStringShape) — A language string has exactly one text and exactly one language.

---

*Generated from kanonak.org/core-rdf@1.2.0/langString. Edit the package, not this page.*
