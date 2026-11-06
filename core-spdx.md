# SPDX

The schema for SPDX licence identifiers and licence exceptions — the vocabulary the generated \`spdx-licenses\` code list at codes.kanonak.org is typed with. Schema only: the licences themselves are projected from the SPDX License List by its producer, never hand-typed. Version 1.0.0's hand-authored licence individuals and its permission, condition and limitation terms (which SPDX does not define) are gone; reference a licence as an entry of the code list instead.

SPDX (the Software Package Data Exchange) maintains the License List — a short, stable identifier for every commonly used licence (`MIT`, `Apache-2.0`, `CC-BY-SA-4.0`) and for licence exceptions (`LLVM-exception`). Identifiers are the currency of licence metadata in package manifests, SBOMs and, for Kanonak, the licence of a media asset or a package. A [License](core-spdx.~License) entry carries its SPDX identifier as its code, the licence's full name as its label, whether it is [OSI Approved](core-spdx.isOsiApproved) and [FSF Libre](core-spdx.isFsfLibre), and [Text URL](core-spdx.textUrl) links to the licence text; a retired identifier carries `owl.deprecated`. An [License Exception](core-spdx.~Exception) is an exception clause that modifies a licence, referenced by the `WITH` operator in an SPDX expression.

- [Details URL](core-spdx.detailsUrl) — The SPDX machine-readable record (JSON) for the licence or exception, carrying its full text.
- [FSF Libre](core-spdx.isFsfLibre) — Whether the Free Software Foundation lists the licence as free. Present only where SPDX records it.
- [License](core-spdx.~License) — A licence on the SPDX License List. The code is the SPDX identifier exactly as SPDX writes it (\`Apache-2.0\`); the label is the licence's full name.
- [License Exception](core-spdx.~Exception) — A licence exception on the SPDX list — an additional permission that modifies a licence, combined with it by \`WITH\` in an SPDX expression (\`GPL-2.0-only WITH…
- [OSI Approved](core-spdx.isOsiApproved) — Whether the Open Source Initiative has approved the licence as open source.
- [Text URL](core-spdx.textUrl) — URLs of the licence or exception text, as SPDX records them (its \`seeAlso\`). Named distinctly because rdfs.seeAlso is a resource reference, and these are…

---

*Generated from kanonak.org/core-spdx@2.2.0. Edit the package, not this page.*
