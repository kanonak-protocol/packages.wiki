# Link

A small, universal vocabulary for outbound web links. A Link is a typed (url, label, description) triple, and the links property attaches a list of them to any resource — a person's profile and code-host pages, a project's repository and docs, a steward's site. Replaces flat single-URL properties with something labelled, described, and repeatable.

A [Link](link.~Link) is the typed form of an HTML anchor: a `url` (where it points), an `rdfs.label` (the human text, e.g. "LinkedIn"), and an optional `rdfs.comment` (a hover description). The universal [Links](link.links) property — no domain, like `rdfs.label` — attaches a list of Links to ANY resource, so the same model serves a person's social profiles, a project's repository, or a publisher's external sites. Each Link is normally an embedded resource of its parent, but the property also accepts a reference to a shared, standalone Link. Links render as a row of real anchors via the look system.

- [Link](link.~Link) — An outbound web link: a url plus a human label (rdfs.label) and an optional description (rdfs.comment). The typed, labelled, repeatable replacement for a bare…
- [Links](link.links) — A list of outbound Links for a resource. No domain is asserted: any resource — a person, a steward, a package, a publisher — may carry links, following the…
- [URL](link.url) — The destination the link points to. An external URL lives here; never inside a \[<!-- -->\[reference\]\] placeholder, which resolves only Kanonak resources.

---

*Generated from kanonak.org/link@1.2.0. Edit the package, not this page.*
