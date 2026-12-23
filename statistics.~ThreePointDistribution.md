*Class*

# Three-Point Distribution

Abstract base for a distribution given by a minimum, a mode and a maximum, as a three-point estimate states it. The minimum and maximum are its support, the least and greatest values it allows, never an interval's bounds.

[Class](core-rdf.~Class)

- **Subclass Of:** [Distribution](statistics.~Distribution)

## Referenced by

### ← Domain

- [Maximum](statistics.maximum) — The greatest value the distribution allows, the upper end of its support.
- [Minimum](statistics.minimum) — The least value the distribution allows, the lower end of its support.
- [Mode](statistics.mode) — The distribution's most likely value, where its density peaks. From its minimum to its maximum.

### ← Ref To

- [Three-Point Distribution Family Shape](statistics.~ThreePointDistributionFamilyShape) — A three-point distribution states its family, never ThreePointDistribution itself.

### ← Subclass Of

- [PERT Distribution](statistics.~PertDistribution) — The Beta-PERT distribution: a Beta distribution stretched over its minimum to its maximum, peaking at its mode, with shape parameters 1 + 4 (mode − minimum) /…
- [Triangular Distribution](statistics.~TriangularDistribution) — A distribution whose density rises in a straight line from its minimum to its mode and falls in a straight line to its maximum. Its mean is (minimum + mode +…

### ← Target Class

- [Three-Point Distribution Family Shape](statistics.~ThreePointDistributionFamilyShape) — A three-point distribution states its family, never ThreePointDistribution itself.
- [Three-Point Distribution Shape](statistics.~ThreePointDistributionShape) — A three-point distribution states one minimum, mode and maximum, its minimum below its maximum and its mode between them.

---

*Generated from kanonak.org/statistics@1.0.0/ThreePointDistribution. Edit the package, not this page.*
