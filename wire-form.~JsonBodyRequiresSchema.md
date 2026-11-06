*Required Rule*

# JsonBodyRequiresSchema

A field typed JsonBody MUST carry wire.bodySchema; any other field type MUST NOT.

The JSON tail's shape must be declared, not discovered at runtime — the schema reference is what lets generators emit a typed parse instead of a bag of unknowns.

---

*Generated from kanonak.org/wire-form@1.2.0/JsonBodyRequiresSchema. Edit the package, not this page.*
