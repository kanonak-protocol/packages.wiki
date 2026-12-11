*Class*

# Node Shape

A shape that targets a class (via targetClass) and groups the PropertyShapes that constrain that class's properties.

[Class](core-rdf.~Class)

- **Subclass Of:** [Shape](core-shacl.~Shape)

## Instances (25)

- [Bernoulli Distribution Shape](statistics.~BernoulliDistributionShape) — A Bernoulli distribution states one probability, from 0 to 1.
- [Beta Distribution Shape](statistics.~BetaDistributionShape) — A Beta distribution states one alpha and one beta, each above zero.
- [ClipShape](math.~ClipShape)
- [CodeListShape](code-lists.~CodeListShape)
- [ConstantGroupShape](wire-form.~ConstantGroupShape)
- [ConstantShape](wire-form.~ConstantShape)
- [Distribution Family Shape](statistics.~DistributionFamilyShape) — A distribution states its family, never Distribution itself.
- [EntryShape](code-lists.~EntryShape)
- [FieldShape](wire-form.~FieldShape)
- [Interval Kind Shape](statistics.~IntervalKindShape) — An interval states its kind, never Interval itself.
- [Interval Shape](statistics.~IntervalShape) — An interval states one lower and one upper bound, the lower at most the upper, and one probability level between 0 and 1.
- [Language String Shape](language-tag.~LangStringShape) — A language string has exactly one text and exactly one language.
- [Log-Normal Distribution Shape](statistics.~LogNormalDistributionShape) — A log-normal distribution states one mean and one standard deviation, each above zero.
- [Normal Distribution Shape](statistics.~NormalDistributionShape) — A normal distribution states one mean and one standard deviation above zero.
- [Quantile Shape](statistics.~QuantileShape) — A quantile states one probability level between 0 and 1.
- [Standard Deviation Shape](statistics.~StandardDeviationShape) — A standard deviation is never negative.
- [Statistic Kind Shape](statistics.~StatisticKindShape) — A statistic states which it is, never Statistic itself.
- [Statistic Shape](statistics.~StatisticShape) — A statistic states one value, and at most one sample size of at least 1.
- [StructShape](wire-form.~StructShape)
- [Three-Point Distribution Family Shape](statistics.~ThreePointDistributionFamilyShape) — A three-point distribution states its family, never ThreePointDistribution itself.
- [Three-Point Distribution Shape](statistics.~ThreePointDistributionShape) — A three-point distribution states one minimum, mode and maximum, its minimum below its maximum and its mode between them.
- [Uncertainty Form Shape](statistics.~UncertaintyFormShape) — A value states its form, never Uncertainty itself.
- [Uniform Distribution Shape](statistics.~UniformDistributionShape) — A uniform distribution states one minimum and one maximum, its minimum below its maximum.
- [UnionShape](wire-form.~UnionShape)
- [VariantShape](wire-form.~VariantShape)

## Referenced by

### ← Domain

- [Closed](core-shacl.closed) — When true, nodes in the focus set may carry ONLY the properties named by this shape's PropertyShape paths (plus any in ignoredProperties) — an undeclared…
- [Expression](shacl-expressions.expression) — A transformations expression every focus node of the shape must satisfy, evaluated with the focus node bound as \`input\`. A shape may hold several, and each is…
- [Ignored Properties](core-shacl.ignoredProperties) — Properties exempt from a closed shape, as an rdf:List — most commonly rdfs.type, which every typed node carries. Only meaningful alongside closed: true.…
- [Property](core-shacl.property) — A PropertyShape that constrains one of the target class's properties.
- [Target Class](core-shacl.targetClass) — The class that a NodeShape applies to.
- [Target Node](core-shacl.targetNode) — A specific node this shape applies to, named directly. The most precise target: the focus set is exactly the listed nodes, independent of their types. Mirrors…
- [Target Objects Of](core-shacl.targetObjectsOf) — The shape applies to every node that is the OBJECT of a statement whose predicate is the given property. The object-position counterpart of targetSubjectsOf.…
- [Target Subjects Of](core-shacl.targetSubjectsOf) — The shape applies to every node that is the SUBJECT of a statement whose predicate is the given property. Structural targeting: the focus set is gathered from…

---

*Generated from kanonak.org/core-shacl@1.9.0/NodeShape. Edit the package, not this page.*
