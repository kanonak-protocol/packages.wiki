# Media Type

The schema for IANA media types — the vocabulary the generated \`media-types\` code list at codes.kanonak.org is typed with. A media type names what a sequence of bytes is (\`image/svg+xml\`, \`application/json\`), so a locator, an asset or a format can say what it resolves to as a reference rather than a string.

A media type (RFC 6838) is a two-part name — a top-level type and a subtype — registered with IANA. The IANA Media Types registry is the source of truth; the `media-types` package at `codes.kanonak.org` is that registry projected by its producer, and this package is the schema. A [Media Type](media-type.~MediaType) entry's code is the full `type/subtype` string; its [Top-Level Type](media-type.topLevelType) is one of the eleven registered top-level types; its [Registration Template](media-type.template) is IANA's registration record and [Specification](media-type.specification) the RFCs or documents that define it. A type the registry has obsoleted or deprecated carries `owl.deprecated`, and `prov.supersededBy` when the registry names the replacement (`application/javascript` was obsoleted in favour of `text/javascript`).

- [application](media-type.~Application) — Data for a particular application, or discrete data that fits no other type.
- [audio](media-type.~Audio) — Audio data.
- [example](media-type.~Example) — Reserved for use in documentation and examples; never registered for real use.
- [font](media-type.~Font) — Font data (RFC 8081).
- [haptics](media-type.~Haptics) — Haptic (touch) data.
- [image](media-type.~Image) — Image data.
- [Media Type](media-type.~MediaType) — A registered IANA media type. The code is the full \`type/subtype\` name (\`image/svg+xml\`); the resource name derives from it with the separators folded to…
- [message](media-type.~Message) — An encapsulated message, such as an email or an HTTP message.
- [model](media-type.~Model) — Model data — 3D models and similar.
- [multipart](media-type.~Multipart) — Data consisting of several parts of independent types.
- [Registered On](media-type.registeredOn) — The date of the registration, where the registry records one.
- [Registration Template](media-type.template) — The URL of IANA's registration record for the media type.
- [Specification](media-type.specification) — The RFCs, Internet-Drafts or other documents the registry cites as defining the media type.
- [text](media-type.~Text) — Textual data.
- [Top-Level Type](media-type.~TopLevelType) — The registered top-level media types — the part before the slash. A closed enumeration; RFC 6838 requires a standards-track RFC to add one.
- [Top-Level Type](media-type.topLevelType) — The top-level type the media type is registered under.
- [Updated On](media-type.updatedOn) — The date the registration was last updated, where the registry records one.
- [video](media-type.~Video) — Video data.

---

*Generated from kanonak.org/media-type@1.2.0. Edit the package, not this page.*
