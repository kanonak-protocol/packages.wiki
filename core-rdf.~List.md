*Class*

# List

The class of RDF Lists

[Class](core-rdf.~Class)

- **Subclass Of:** [Resource](core-rdf.~Resource)

## Instances (1)

- [Nil](core-rdf.nil) — The empty list, with no items in it

## Referenced by

### ← Domain

- [First](core-rdf.first) — The first item in the subject RDF list
- [Rest](core-rdf.rest) — The rest of the subject RDF list after the first item

### ← Range

- [Disjoint Union Of](core-owl.disjointUnionOf) — Declares the subject class as the disjoint union of the listed classes — i.e. equivalent to their \`unionOf\` AND every pair of listed classes is \`disjointWith\`.…
- [Distinct Members](core-owl.distinctMembers) — The property for declaring a list of pairwise different individuals
- [Has Key](core-owl.hasKey) — Declares that the listed properties (an \`rdf:List\` of ObjectProperty / DatatypeProperty values) jointly identify individuals of the subject class — i.e. two…
- [Ignored Properties](core-shacl.ignoredProperties) — Properties exempt from a closed shape, as an rdf:List — most commonly rdfs.type, which every typed node carries. Only meaningful alongside closed: true.…
- [In](core-shacl.in) — The closed set of permitted values for the property, as an rdf:List. Generated as a literal union type.
- [Intersection Of](core-owl.intersectionOf) — The property for defining a class as an intersection of other classes
- [Members](core-owl.members) — Carries the list of participants for an n-ary axiom — a \`distinctMembers\`/\`AllDifferent\`, \`AllDisjointClasses\`, or \`AllDisjointProperties\` instance. The value…
- [One Of](core-owl.oneOf) — The property for defining a class by enumeration of its individuals
- [Property Chain Axiom](core-owl.propertyChainAxiom) — Declares that an ObjectProperty is the composition of a chain of other ObjectProperties — e.g. \`hasParent o hasParent ⊑ hasGrandparent\`. The value is an…
- [Rest](core-rdf.rest) — The rest of the subject RDF list after the first item
- [Union Of](core-owl.unionOf) — The property for defining a class as a union of other classes

---

*Generated from kanonak.org/core-rdf@1.2.0/List. Edit the package, not this page.*
