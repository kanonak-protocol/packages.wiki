# Core Prose

Prose datatypes for Kanonak. Defines Markdown (with validated inline references) and SubstitutableString, plus a universal documentation property — the Markdown counterpart of rdfs.comment that applies to any resource.

The **core-prose** package gives Kanonak a place for human-facing writing that is still part of the graph. [Markdown](core-prose.~Markdown) is a datatype whose `[<!-- -->[reference]]` placeholders resolve through the object model and are validated, so prose can link to resources without magic strings. [Substitutable String](core-prose.~SubstitutableString) carries those same `[<!-- -->[reference]]` placeholders for any templated text (bare, alias-qualified, or with a `|display label`); Markdown is the CommonMark-flavoured subtype. (Prose references are ALWAYS `[<!-- -->[reference]]` — never `{{…}}`, which is an unrelated, now-removed look SVG-tier syntax replaced by tx.Expression.) The [Documentation](core-prose.documentation) property is the Markdown counterpart of rdfs.comment: it has no domain, so any resource — a package, a class, an instance — can describe itself richly. This very description is a documentation value.

- [Documentation](core-prose.documentation) — Long-form prose describing a resource. The Markdown counterpart of rdfs.comment: where comment is a short, plain one-liner, documentation is rich CommonMark…
- [Markdown](core-prose.~Markdown) — A SubstitutableString whose surrounding text is CommonMark markdown. The reference contract is identical to SubstitutableString; the markdown flavour only…
- [Substitutable String](core-prose.~SubstitutableString) — A string that may embed \[<!-- -->\[reference\]\] placeholders. Each placeholder names a Kanonak resource resolved through the containing document's import closure - bare…

---

*Generated from kanonak.org/core-prose@1.4.0. Edit the package, not this page.*
