# Protocols

Vocabulary for modeling a protocol as data — the conventions, rules, and worked examples that govern how a system is used or implemented. Vocabulary only; the organizations that steward protocols live in the stewards package.

The **protocols** vocabulary treats a specification as a graph rather than prose. A [Protocol](protocols.~Protocol) groups its concerns into [Convention](protocols.~Convention)s; each convention carries [Rule](protocols.~Rule)s (what must hold) and [Example](protocols.~Example)s (what conformance looks like). [Protocol Layer](protocols.~ProtocolLayer) classifies where a convention sits in a layered architecture. This package is deliberately vocabulary-only — Steward instances and the lineage properties that once lived here were moved out so the vocabulary stays free of any particular catalog of organizations.

- [Communication Layer](protocols.communication-layer)
- [Convention](protocols.~Convention)
- [Created Date](protocols.createdDate) — ISO date (yyyy-mm-dd) on which the protocol was first published
- [Description](protocols.description) — Explanation of what the example demonstrates. May embed \[<!-- -->\[reference\]\] links to related Kanonak resources.
- [Discovery Layer](protocols.discovery-layer)
- [Example](protocols.~Example)
- [Example Body](protocols.body) — The worked example as Markdown. Use a fenced code block (\`\`\`yaml, \`\`\`ts, …) so the code is syntax-highlighted, and interleave prose, lists, and multiple blocks…
- [Forbidden Rule](protocols.~ForbiddenRule) — A rule that MUST NOT be followed
- [Governance Layer](protocols.governance-layer)
- [Guidance Layer](protocols.guidance-layer)
- [Has Convention](protocols.hasConvention) — Links a protocol to a convention it defines
- [Has Forbidden Rule](protocols.hasForbiddenRule) — A forbidden rule (MUST NOT) that is part of this convention
- [Has Invalid Example](protocols.hasInvalidExample) — An invalid example illustrating a violation of this convention
- [Has Recommended Rule](protocols.hasRecommendedRule) — A recommended rule (SHOULD) that is part of this convention
- [Has Required Rule](protocols.hasRequiredRule) — A required rule (MUST) that is part of this convention
- [Has Valid Example](protocols.hasValidExample) — A valid example illustrating conformance to this convention
- [Integration Layer](protocols.integration-layer)
- [Invalid Example](protocols.~InvalidExample) — An example that violates a convention
- [Layer](protocols.layer) — Links a protocol to the layer of the agentic stack it occupies
- [Protocol](protocols.~Protocol) — A protocol - a named set of conventions governing how a system is used or implemented
- [Protocol Layer](protocols.~ProtocolLayer) — A layer in the agentic protocol stack describing what role a protocol plays (tool access, agent-to-agent communication, discovery, guidance, governance)
- [Rationale](protocols.rationale) — The reasoning behind the rule. May embed \[<!-- -->\[reference\]\] links to related resources and to the prior art it draws on.
- [Recommended Rule](protocols.~RecommendedRule) — A rule that SHOULD be followed
- [Required Rule](protocols.~RequiredRule) — A rule that MUST be followed
- [Rule](protocols.~Rule)
- [Specification URL](protocols.specificationUrl) — A URL pointing to the canonical specification for the protocol
- [Steward](protocols.~Steward) — An organization or body that governs, maintains, or sponsors a protocol. Steward instances are open-world reference data and live in the kanonak.org/stewards…
- [Steward](protocols.steward) — Links a protocol to the organization that governs or maintains it. Accepts either a single Steward reference or a YAML list of Steward references when a…
- [Steward URL](protocols.stewardUrl) — The primary public URL for a steward organization
- [Summary](protocols.summary) — Brief description of what this convention covers. May embed \[<!-- -->\[reference\]\] links to related Kanonak resources.
- [Text](protocols.text) — The normative text of the rule. May embed \[<!-- -->\[reference\]\] links to the Kanonak resources the rule governs.
- [Tool Layer](protocols.tool-layer)
- [Valid Example](protocols.~ValidExample) — An example that conforms to a convention
- [Value](protocols.value) — A short, exact LITERAL demonstrated by the example — a single snippet kept verbatim and machine-readable (extractable, testable). Rendered as plain…

---

*Generated from kanonak.org/protocols@2.3.0. Edit the package, not this page.*
