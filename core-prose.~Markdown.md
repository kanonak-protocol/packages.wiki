*Datatype*

# Markdown

A SubstitutableString whose surrounding text is CommonMark markdown. The reference contract is identical to SubstitutableString; the markdown flavour only affects how derivations render the value - verbatim into markdown output, through a renderer into HTML. Placeholders inside fenced or inline code are left untouched.

[Datatype](core-rdf.~Datatype)

- **Subclass Of:** [Substitutable String](core-prose.~SubstitutableString)

## Referenced by

### ← Range

- [Alternatives Considered](provenance.alternativesConsidered) — The options that were weighed and set aside, and why. May embed \[<!-- -->\[reference\]\] links.
- [Consequences](provenance.consequences) — What follows from the decision - the trade-offs accepted and the obligations it creates. May embed \[<!-- -->\[reference\]\] links.
- [Context](provenance.context) — The situation and forces that made the decision necessary. May embed \[<!-- -->\[reference\]\] links.
- [Decision](provenance.decision) — The choice that was made. May embed \[<!-- -->\[reference\]\] links.
- [Description](protocols.description) — Explanation of what the example demonstrates. May embed \[<!-- -->\[reference\]\] links to related Kanonak resources.
- [Documentation](core-prose.documentation) — Long-form prose describing a resource. The Markdown counterpart of rdfs.comment: where comment is a short, plain one-liner, documentation is rich CommonMark…
- [Example Body](protocols.body) — The worked example as Markdown. Use a fenced code block (\`\`\`yaml, \`\`\`ts, …) so the code is syntax-highlighted, and interleave prose, lists, and multiple blocks…
- [Rationale](protocols.rationale) — The reasoning behind the rule. May embed \[<!-- -->\[reference\]\] links to related resources and to the prior art it draws on.
- [Summary](protocols.summary) — Brief description of what this convention covers. May embed \[<!-- -->\[reference\]\] links to related Kanonak resources.
- [Text](protocols.text) — The normative text of the rule. May embed \[<!-- -->\[reference\]\] links to the Kanonak resources the rule governs.

---

*Generated from kanonak.org/core-prose@1.4.0/Markdown. Edit the package, not this page.*
