*Datatype*

# Substitutable String

A string that may embed \[<!-- -->\[reference\]\] placeholders. Each placeholder names a Kanonak resource resolved through the containing document's import closure - bare (\[<!-- -->\[seattle\]\]), alias-qualified (\[<!-- -->\[us.portland\]\]), or a local entity. An optional display label follows a pipe, e.g. \[<!-- -->\[seattle\|the Emerald City\]\]. All other text is opaque to the SDK.

[Datatype](core-rdf.~Datatype)

- **Subclass Of:** [String](core-xsd.string)

## Referenced by

### ← Subclass Of

- [Markdown](core-prose.~Markdown) — A SubstitutableString whose surrounding text is CommonMark markdown. The reference contract is identical to SubstitutableString; the markdown flavour only…

---

*Generated from kanonak.org/core-prose@1.4.0/SubstitutableString. Edit the package, not this page.*
