# Code Grammars

Declarative syntax-highlighting grammars for fenced code blocks in Markdown prose. A CodeGrammar is an ordered list of token rules (a regex paired with a TokenClass); the SDK ships one generic scanner that applies them, so a publisher adds a new language by authoring a grammar here rather than changing renderer code. Token colors are a theme concern and live in the look stylesheet.

Highlighting is split three ways so each layer stays in its proper home. The **mechanism** is a single language-neutral scanner in the SDK: given an ordered rule list it walks the source left to right, first match wins, emitting a `kan-tok-<class>` span per token. The **intent** is declarative and lives here — each [Code Grammar](code-grammars.~CodeGrammar) names a fence `language` and lists [Token Rule](code-grammars.~TokenRule)s, each pairing a regex `pattern` with a [Token Class](code-grammars.~TokenClass) (the shared categories themes target, like [Keyword](code-grammars.keyword) or [String](code-grammars.string)). The **theme** — which color each TokenClass renders in — is CSS in the look stylesheet. Ships grammars for [YAML](code-grammars.yaml) and [Bash](code-grammars.bash); bring another language (C#, SQL, …) by publishing a CodeGrammar in your own package, no SDK change.

- [Bash](code-grammars.bash)
- [Boolean](code-grammars.boolean) — Boolean / null-like keywords.
- [Code Grammar](code-grammars.~CodeGrammar) — A syntax-highlighting grammar for one fenced-code language: a \`language\` tag (matched against the fence info string) plus an ordered list of token \`rule\`s…
- [Comment](code-grammars.comments) — Comments and documentation.
- [Flag](code-grammars.flag) — Command-line flags / options.
- [Key](code-grammars.key) — Mapping keys / property names.
- [Keyword](code-grammars.keyword) — Language keywords.
- [Language](code-grammars.language) — The fence info string this grammar highlights, e.g. "yaml" for a \`\`\`yaml block. Matched verbatim against the fence's first word.
- [Number](code-grammars.number) — Numeric literals (including dotted versions).
- [Operator](code-grammars.operator) — Operators and pipes.
- [Pattern](code-grammars.pattern) — A JavaScript-flavored regular expression, applied anchored (sticky) at the current scan position. Plain data, not a Kanonak reference.
- [Punctuation](code-grammars.punctuation) — Structural punctuation.
- [Rule](code-grammars.rule) — The grammar's token rules, applied in list order, first match wins.
- [String](code-grammars.string) — String and quoted literals.
- [Token Class](code-grammars.~TokenClass) — A token category that themes color. The class's name becomes the CSS class on the emitted span (\`kan-tok-\<name\>\`), so the look stylesheet can style all…
- [Token Class](code-grammars.tokenClass) — The TokenClass a rule paints when its pattern matches.
- [Token Rule](code-grammars.~TokenRule) — One highlighting rule — a regex \`pattern\` and the \`tokenClass\` it paints when matched at the current scan position. Rules are applied in list order; the first…
- [YAML](code-grammars.yaml)

---

*Generated from kanonak.org/code-grammars@1.2.0. Edit the package, not this page.*
