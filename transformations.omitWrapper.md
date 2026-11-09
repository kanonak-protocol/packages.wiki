*Datatype Property*

# Omit Wrapper

When true, the backend suppresses its default chrome — e.g. the HTML backend's \`\<!DOCTYPE html\>...\<style\>...\</style\>...\</html\>\` shell and the \`\<dl class="metadata"\>\` block — and emits only the rendered children. Use when the transformation builds the entire HTML document itself (e.g. publisher layout transformations that inline their own CSS / nav / chrome). Backends that have no chrome (JSON, plain Markdown) ignore this flag.

[Datatype Property](core-owl.~DatatypeProperty)

- **Domain:** [Format Override](transformations.~FormatOverride)
- **Range:** [Boolean](core-xsd.boolean)

---

*Generated from kanonak.org/transformations@3.21.0/omitWrapper. Edit the package, not this page.*
