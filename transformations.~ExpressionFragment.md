*Class*

# Expression Fragment

A named, reusable Expression body. Authored as a top-level subject; invoked via a CallFragment node that references it by URI. Cycles in fragment calls are caught by the loader (16-deep recursion cap). Note that ExpressionFragment is NOT subClassOf Expression — it's a HOLDER for an Expression body, addressed by URI rather than nested inline.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Instances (2)

- [as-attribute-value](universal-derivations.as-attribute-value)
- [render-value](universal-derivations.render-value)

## Referenced by

### ← Domain

- [Body](transformations.body) — The Expression body invoked when this fragment is called.

### ← Range

- [Fragment Ref](transformations.fragmentRef)

---

*Generated from kanonak.org/transformations@3.20.0/ExpressionFragment. Edit the package, not this page.*
