*Protocol*

# Kanonak Protocol

The Kanonak Protocol — an open protocol for defining, versioning, and sharing semantic ontologies across distributed publishers, with no central registry required. This package documents the foundational rules every Kanonak document obeys regardless of which vocabulary it uses: how URIs identify entities and map bijectively to canonical https URLs, how fragments address embedded resources while query strings carry view state, how publishers and packages are named, how a client discovers a publisher's sources and versions, and how a representation-independent canonical hash establishes package identity. Vocabulary-specific guidance — including how the look authoring surface styles classes (see the look-conventions package) — lives in sibling \*-conventions packages alongside each vocabulary; the per-convention summaries and rules below carry the detail.

[Protocol](protocols.~Protocol)

- **Author:** [Paul Fryer](people.paul-fryer)

## Conventions

### URI Structure

Kanonak URIs uniquely identify entities using the format publisher/package@version/name

**Has Required Rule**

| Text | Rationale |
| --- | --- |
| Kanonak URIs MUST follow the format publisher/package@version/name where all components are required | Standardized URI format ensures global uniqueness and enables automatic resolution across namespaces and package registries |
| Each Kanonak URI MUST uniquely identify exactly one entity across the entire Kanonak ecosystem | Guarantees unambiguous entity references and prevents naming conflicts through publisher namespacing |

##### core-rdf-class-uri

Valid Kanonak URI referencing the Class entity from the core-rdf package

- **Value:** kanonak.org/core-rdf@1.0.0/Class

##### missing-publisher-and-version

Invalid - missing publisher domain and version components

- **Value:** mypackage/Entity

<!-- LookRenderer.Details: no properties -->

### Canonical URL Form

Every Kanonak URI deterministically maps to a canonical https URL of the form `https://publisher/package/version/name` (no trailing slash). The URL is the public-web representation; the URI is the protocol- native form. Both forms round-trip via structural pattern matching; tools interconvert without consulting publisher infrastructure or any per-publisher routing tables.

**Has Required Rule**

| Text | Rationale |
| --- | --- |
| The canonical URL MUST be derivable from any Kanonak URI by structural substitution: the URI \`publisher/package@version/name\` maps to the URL \`https://publisher/package/version/name\`. Inversely, any URL matching this structural pattern MUST parse back to its source URI without consulting any publisher infrastructure. | Bijective URI/URL mapping is what lets the same content serve a traditional web browser AND a Kanonak Browser from one source: a link emitted as \`https://...\` works in a web browser by following the URL to the published static rendering, AND in a Kanonak Browser by parsing the URL back to a URI and navigating internally. No per-tool link form, no scheme registration, no publisher-side routing config — just the protocol's structural guarantee. |
| The canonical URL MUST NOT include a trailing slash. Fragments (see uri-fragments) append directly: \`https://publisher/package/version/name\#path\`. | Trailing slash + fragment composes awkwardly (\`.../name/\#path\` reads as if the fragment lives inside a directory). Without the slash, \`.../name\#path\` reads as the embedded thing inside \`name\` — which is the actual semantic. Static-site hosting handles the no-slash form via extension stripping, extensionless routing, or server-side rewrites; that's a deployment choice, not a protocol decision. |

**Has Forbidden Rule**

| Text | Rationale |
| --- | --- |
| Publishers MUST NOT introduce non-canonical URL paths that require per-publisher routing tables to map back to URIs. Pretty paths come from THOUGHTFUL PACKAGE NAMING, not from custom routing — a publisher who wants \`/timeline\` names their package \`timeline\` and addresses the canonical URL \`/timeline/\<version\>/\<name\>\`. | Non-canonical paths break URL → URI deterministic mapping. Any tool that would navigate via such a URL has to either guess (wrong) or fetch and interpret the publisher's routing config (slow and brittle). The constraint is generative — it forces publishers to model their site shape into their package names, which is exactly the modeling discipline the protocol exists to enable. Custom-routing escape hatches were considered and explicitly deferred during the original URL-convention design. |

##### direct-mapping

Direct structural mapping. The URL is web-portable (works in any browser); the URI is compact for in-protocol references.

- **Value:** URI: example.com/snapshot@1.0.6/view URL: https://example.com/snapshot/1.0.6/view

##### with-fragment

With no trailing slash, the fragment appends directly. See uri-fragments for the fragment grammar.

- **Value:** URL: https://example.com/snapshot/1.0.6/view\#header.title

##### trailing-slash

Wrong - trailing slash conflicts with fragment composition and introduces directory semantics not native to Kanonak's resource model.

- **Value:** https://example.com/snapshot/1.0.6/view/

##### custom-routing

Wrong - non-canonical paths break URL → URI deterministic mapping. Pretty paths come from thoughtful package naming, not custom routing tables.

- **Value:** https://example.com/snapshots/latest/

<!-- LookRenderer.Details: no properties -->

### URI Fragments

URI fragments (after `#`) address embedded resources within a parent. The fragment payload is a path expressed in dot-bracket notation: dot for dict-keyed (named) embedded properties, `[N]` for positional list items by 0-based index. Tools resolve fragments by traversing the parent's parsed graph (SubjectKanonak.statement[]).

**Has Required Rule**

| Text | Rationale |
| --- | --- |
| Fragment payloads MUST follow dot-bracket path notation with two traversal mechanisms: - \`name\`: traverse by dict-key name (for dict-keyed embeddeds) or by property name (for properties on a subject or embedded). - \`\[N\]\`: index into a list value by 0-based position. Works for ANY list value, whether items are dict-keyed or positional. - \`.\`: separates path segments. The two mechanisms compose freely. For lists where items have dict-key names, BOTH \`name\` and \`\[N\]\` resolve to the same item; the name form is preferred for stability (an index shifts when items reorder; a dict-key name does not). | Mirrors JSONPath / jq-style addressing, which is familiar to anyone who's worked with structured-data tools. Supporting both traversal mechanisms gives consumers the right tool for the situation: name-based addressing for stability when sharing and bookmarking, position-based addressing when the user knows "the first item" but not its name (or when items have no names at all). |
| Tools resolving a fragment MUST traverse the parent resource's parsed graph (\`SubjectKanonak.statement\[\]\`) following the fragment's path segments to locate the target EmbeddedKanonak. UI tools that highlight or scroll-to embedded content SHOULD support prefix-based parent-highlighting — a parent container with fragment path \`address\` highlights when the user navigates to \`address.city\`. | Fragment navigation is meaningful only if it surfaces visually: scrolling to the right place, highlighting it, expanding any collapsed parents. Prefix-based parent matching makes the highlight follow the path naturally as users drill in. |

**Has Forbidden Rule**

| Text | Rationale |
| --- | --- |
| Fragments MUST NOT carry UI / consumer state (view selectors, filter state, pagination, locale). All such state belongs in the query string (see uri-query-strings). The fragment IS the protocol-level resource address — nothing else. | Mixing state into the fragment would break the addressing invariant: stripping the fragment must always leave the URL pointing at the parent resource, never at a different resource or a different sub-address. Keeping state in \`?...\` and addressing in \`\#...\` makes both round-trip cleanly through sharing, copying, and bookmarking. |

##### simple-property

Fragment "address" addresses the embedded address resource within the alice top-level resource.

- **Value:** https://acme.com/employees/1.0.0/alice\#address

##### nested-named

Two-level traversal: alice's address embedded, then its city property within.

- **Value:** https://acme.com/employees/1.0.0/alice\#address.city

##### positional-then-named

First member positionally, then their name property. Mixed positional + named composition.

- **Value:** https://acme.com/teams/1.0.0/engineering\#members\[0\].name

##### deep-named

Three-level dict-keyed traversal — typical of property-bag ontologies with nested named embeddeds.

- **Value:** https://example.com/strategies/1.0.0/managed-futures-trend\#hasFitnessScore.fit-quiet.scoreValue

##### equivalent-name-and-index

Both URLs resolve to the same scoreValue. The first form traverses by dict-key name (`fit-quiet`), the second by positional index (`[0]`). Either is valid; the name form survives item reordering, the index form is useful when the consumer knows position but not name.

- **Value:** https://example.com/strategies/1.0.0/managed-futures-trend\#hasFitnessScore.fit-quiet.scoreValue https://example.com/strategies/1.0.0/managed-futures-trend\#hasFitnessScore\[0\].scoreValue

##### state-in-fragment

Wrong - "view=html" is UI state, not a resource address. Belongs in the query string (`?view=html`), not the fragment.

- **Value:** https://example.com/snapshot/1.0.6/view\#view=html

- **Informed By:** [RFC 9535: JSONPath - Query Expressions for JSON](kanonak-protocol.jsonpath-rfc-9535)

### URI Query Strings

Query strings (after `?`) carry UI and consumer state — Browser tab selector, derivation variant, pagination, filter state, locale, theme. They MUST NOT carry resource addressing; the URI plus its fragment is the complete resource address.

**Has Required Rule**

| Text | Rationale |
| --- | --- |
| Query string keys MUST express UI / consumer state, never resource addressing. Stripping the query string MUST leave the URL pointing at the same resource at the same level of detail. | Resource identity belongs in the path + fragment so URIs and URLs round-trip cleanly and so deep links survive when consumers strip \`?...\` state for canonical sharing. Mixing addressing into the query (e.g. \`?id=...\`) would re-introduce per-publisher routing tables that canonical-url-form's forbidden rule explicitly rules out. |

##### view-selector

`?view=markdown` selects which Browser tab to open (HTML, Markdown, Source, etc.). Same resource, different consumer rendering.

- **Value:** https://example.com/snapshot/1.0.6/view?view=markdown

##### variant-selector

`?variant=compact` selects a different derivation variant for the same (resource, format) pair. Resource identity unchanged.

- **Value:** https://example.com/snapshot/1.0.6/view?variant=compact

##### fragment-plus-query

Both fragment (resource sub-address) and query (UI state) compose cleanly. Stripping the query leaves a valid resource URL; stripping the fragment leaves a valid parent URL.

- **Value:** https://acme.com/employees/1.0.0/alice\#address.city?view=html

##### addressing-in-query

Wrong - resource addressing in the query string. Everything that identifies WHICH resource MUST live in the URL path + fragment. The query string is for state ABOUT the consumer's view, not WHICH resource is being viewed.

- **Value:** https://example.com/?resource=snapshot@1.0.6/view

<!-- LookRenderer.Details: no properties -->

### Publisher Naming

Publishers must be domain-based identifiers to establish ownership and enable registry discovery

**Has Required Rule**

| Text | Rationale |
| --- | --- |
| Publisher identifiers MUST be valid domain names containing at least one dot character | Domain-based publishers establish clear organizational ownership, enable automatic registry discovery via .well-known endpoints, and prevent naming conflicts through DNS |
| Publishers MUST control the domain name used in their publisher identifier | Ensures authenticity and prevents namespace squatting by requiring verifiable domain ownership |

##### kanonak-org

Official Kanonak Protocol publisher using a .org domain

- **Value:** kanonak.org

##### acme-com

Company publisher using a .com domain

- **Value:** acme.com

##### not-a-domain

Invalid - not a domain name. Must use domain-based identifier like myproject.org or myproject.dev

- **Value:** myproject

<!-- LookRenderer.Details: no properties -->

### Publisher Discovery

A publisher's discovery document, `/.well-known/kanonak.json`, is the one entry point a client reads: it says the domain is a Kanonak publisher, where a version's source is, where a package's versions are, where a version's release lock is, and which packages are its entry points. Every other resource is found from it.

**Has Required Rule**

| Text | Rationale |
| --- | --- |
| The discovery document is a JSON object at \`https://{publisher}/.well-known/kanonak.json\`, the one path the protocol fixes (RFC 8615). Its fields are \`version\`, the document's format, \`1\`, which is required; \`package\_url\_template\`, where a version's source is, filled with \`{publisher}\`, \`{package}\` and \`{version}\`; \`versions\_url\_template\`, where a package's versions are, filled with \`{publisher}\` and optionally \`{package}\`; \`release\_lock\_url\_template\`, where a version's release lock is, filled with \`{publisher}\`, \`{package}\` and \`{version}\`; and \`featured\_packages\`, the bare names of the publisher's entry-point packages. Each template MUST be an \`https\` URL, and MUST use no placeholder but the ones its field fills. | A template is filled by structural substitution, as the canonical URL is, so any client builds the same URL from it. A versions resource lists every version of a package, so no \`{version}\` can name one. |
| A client MUST ignore every field of the discovery document it doesn't understand, and read the ones it does. | A field added to the document later is then a minor version of this protocol: a client written before it still reads the document, and takes the field's default. NuGet's service index requires the same of its clients. |
| A client MUST refuse a discovery document whose \`version\` it doesn't know, naming the version and the document's URL. | Since \`unknown-fields-rule\` makes every new field a minor, a new \`version\` is only ever for a change a client written before it can't read, such as a field whose meaning changes. A client that read that format as the one it knows would read the change wrong, and say nothing. Stated before a second format exists, it binds every client written against the first. |
| The versions resource is a \`kanonak.lock\`, in the shape \`lock-lines-rule\` describes. A \`versions\_url\_template\` without \`{package}\` names one lock holding every package the publisher serves. One with \`{package}\` names a lock per package, holding that package's entry alone. A client reads a package's versions only at the URL the template gives. | The template's shape is the publisher's strategy, so no separate field states it. One file suits a publisher whose inventory fits in it. A file per package suits one too large for a single file, or one that authorizes each package on its own. |
| A client reads an absent field as its default, and a publisher that serves no discovery document, answering 404, as one that sets no field. \`package\_url\_template\` defaults to \`https://{publisher}/{package}/{version}.kan.yml\`. \`versions\_url\_template\`, when absent, means the lock at \`https://{publisher}/kanonak.lock\`, and for a package that lock doesn't list, the lock at \`https://{publisher}/{package}/kanonak.lock\`. \`release\_lock\_url\_template\` defaults to \`https://{publisher}/{package}/{version}/kanonak.lock\`. \`featured\_packages\` defaults to none. A client reads only a 404 as absent, for the discovery document, a versions resource or a release lock. Any other failure, or no answer, is an error naming the URL, and a 401 is answered by authenticating, as \`gated-discovery-rule\` says. | The defaults are the paths publishers served before these fields existed, so a publisher serving at them stays conformant without setting anything. A default a reader can't see is still a default the reader has to know, so a publisher whose document others learn from, as kanonak.org's, sets every field. A client that read a failure as absent would fetch a publisher whose sources live elsewhere at the defaults, and say nothing. |
| A publisher that authenticates its requesters serves its discovery document behind the same authentication as everything else. A client finds where to authenticate from the publisher's always-public \`/.well-known/oauth-protected-resource\` document (RFC 9728), never from the discovery document. | A gated publisher's discovery document names its templates and its featured packages, which are part of what it gates. A link to its authorization server inside that document couldn't reach the client that needs it to authenticate. |
| A publisher MUST answer a request for a package the requester may not see, its source or its versions, with 404, as it answers one that doesn't exist. | A 403 would tell whoever probes a name that the package exists. A 404 says nothing either way, as a code host answers a request for a private repository. |
| Revoking a requester's access refuses its next request, and nothing more. A publisher MUST NOT rely on caching, or on any expiry, to withdraw what a consumer already fetched: a consumer that locked and fetched a version can still build from it offline. | A version's bytes never change, and a consumer's lock holds their sha256 so it can rebuild without asking again. What a consumer already holds can't be recalled, so a permission is enforced only when a request is made. |

**Has Recommended Rule**

| Text | Rationale |
| --- | --- |
| A publisher SHOULD serve a discovery document. One whose sources or versions aren't at the defaults has to, since a client reads a publisher that serves none as one that keeps them there. | A client that knows only a publisher's domain needs one place to start. Every other resource is named by a template in this document, so a publisher can host its sources and its versions wherever it can serve them, and tell every client in one file. |
| A client MAY cache a version's source indefinitely, and SHOULD cache a versions resource only briefly. A publisher that authenticates its requesters SHOULD mark every response it gates \`Cache-Control: private\`, with \`Vary: Authorization\`. | A published version's bytes never change, while a versions resource changes with each publish. A shared cache that stored a gated response could serve it to a requester the publisher never authorized. |
| A publisher SHOULD send an \`ETag\` with each versions resource, and a client refreshing one it holds SHOULD send that value in \`If-None-Match\`, so a versions resource that hasn't changed costs a \`304 Not Modified\` and no body. | A client reads a package's versions again each time it writes a lock, and most packages haven't changed since its last read. Cargo's sparse index is refreshed the same way. |
| A publisher SHOULD serve each version's release lock at its \`release\_lock\_url\_template\`: a \`kanonak.lock\` holding the version and every package in the closure it resolved when it was published, each at the version it resolved to then, with its \`resolved\` URL and the sha256 \`integrity\` of its bytes, and no \`lines\`. It is recorded once, when the version is published, and never changes. A version published before its publisher served release locks gets one recorded once, from the versions each package's publisher had published when that version was published. | A range resolved again later gives whatever is newest then, so the closure a version was validated against survives only as a record. What identifies a version reads the versions its text states (\`stated-version-rule\`), but code generated from a version may be made against the closure it resolved when it was published, and this is where a consumer finds that closure. Its default path, beside the version's source, can't be a resource's URL, since a dotted name reads as \`alias.name\` and so names no resource. |

##### kanonak-org-discovery

kanonak.org's document, with every field set, its defaults included, so it shows the whole format. Its versions are one lock for every package it serves.

- **Value:** https://kanonak.org/.well-known/kanonak.json: { "version": 1, "package\_url\_template": "https://kanonak.org/{package}/{version}.kan.yml", "versions\_url\_template": "https://kanonak.org/kanonak.lock", "release\_lock\_url\_template": "https://kanonak.org/{package}/{version}/kanonak.lock", "featured\_packages": \["core-kanonak", "core-rdf", "core-owl", "core-xsd", "core-prose", "core-shacl"\] }

##### release-lock

shapes 2.1.0 imports "units ^ 1.2.0", and units 1.3.0 was the newest when shapes 2.1.0 was published. Its release lock records units at 1.3.0, and keeps saying so after units 1.4.0 is published, while a lock written then would take 1.4.0.

- **Value:** https://example.com/shapes/2.1.0/kanonak.lock: version: "1" lastUpdated: "" packages: example.com/shapes: version: 2.1.0 resolved: https://example.com/shapes/2.1.0.kan.yml integrity: sha256:… dependencies: example.com/units: 1.3.0 example.com/units: version: 1.3.0 resolved: https://example.com/units/1.3.0.kan.yml integrity: sha256:… dependencies: {}

##### versions-per-package

A publisher too large for one lock serves a lock per package, each holding that package's entry alone, and features no package.

- **Value:** https://example.com/.well-known/kanonak.json: { "version": 1, "package\_url\_template": "https://example.com/{package}/{version}.kan.yml", "versions\_url\_template": "https://example.com/{package}/kanonak.lock" } The versions of example.com/shapes: https://example.com/shapes/kanonak.lock

##### hosted-elsewhere

A publisher that can't serve at its domain root serves only its discovery document there, and moves its sources and its versions to another host.

- **Value:** https://example.com/.well-known/kanonak.json: { "version": 1, "package\_url\_template": "https://cdn.example.net/example.com/{package}/{version}.kan.yml", "versions\_url\_template": "https://cdn.example.net/example.com/kanonak.lock", "featured\_packages": \["shapes"\] }

##### defaults-only

Conformant: each absent field takes its default, so the sources are at `https://{publisher}/{package}/{version}.kan.yml` and the versions at `https://{publisher}/kanonak.lock`.

- **Value:** { "version": 1 }

##### versions-by-version

Invalid: a versions resource lists every version of a package, so `{version}` isn't one of its placeholders.

- **Value:** "versions\_url\_template": "https://example.com/{package}/{version}/kanonak.lock"

##### plain-http-template

Invalid: every template is an `https` URL.

- **Value:** "package\_url\_template": "http://example.com/{package}/{version}.kan.yml"

- **Documentation:** \*\*A known risk, with no rule yet.\*\* A client may be configured with its own package URL template, overriding the publisher's, to fetch every version through a mirror. A template that applies to every publisher, as a mirror's does, also receives the names of a gated publisher's packages each time a client fetches one, whether or not the mirror can serve them. Which templates may take a gated publisher's requests waits until it's decided. Go's \`GOPRIVATE\` keeps private module paths away from public proxies for the same reason.

### Package Naming

Package names are lowercase-hyphen identifiers that describe the domain of entities they contain, with plural forms reserved for category packages so the singular form is available for instances inside them

**Has Required Rule**

| Text | Rationale |
| --- | --- |
| Package names MUST start with a lowercase letter and contain only lowercase letters, numbers, and hyphens (no periods) | Lowercase with hyphens ensures compatibility with file systems, URLs, and OCI registries while maintaining readability. Periods are reserved for alias.resource reference syntax. |

**Has Recommended Rule**

| Text | Rationale |
| --- | --- |
| Use hyphen notation to create descriptive package names for related ontologies | Hyphen notation enables logical grouping of related packages while avoiding conflicts with alias.resource reference syntax |
| Packages that define a class or are expected to contain multiple related instances SHOULD use a plural kebab-case noun (protocols, stewards, people, formats, code-grammars), so the singular form stays available for the instances inside them | A category package is a namespace for a family of things; naming it after the family rather than a single member leaves the singular name free to identify one member without a YAML duplicate key collision with the package declaration. This is how the package "stewards" can contain an instance named "w3c-cg" without either the document having a duplicate top-level key or forcing the instance into a non-conforming PascalCase name. |
| A package that exists specifically to describe one concrete entity MAY use a singular name that matches the entity it describes (e.g., canonical-form, kanonak-protocol), provided the singleton instance inside uses a different kebab-case name so the package declaration and the instance do not collide on the same top-level YAML key | Instance packages are named after the thing they describe, which makes the obvious instance name collide with the package name. Resolving the collision by giving the instance a longer, descriptive kebab-case name (canonical-form-spec, kanonak-protocol-spec) keeps the package name short and recognizable while still following the kebab-case-for-instances rule. |

**Has Forbidden Rule**

| Text | Rationale |
| --- | --- |
| Category packages MUST NOT use a singular name that shadows the class or instance they host - for example, a package named "protocol" that defines the Protocol class, or a package named "person" that holds a single Person instance | A singular category package name forces every consuming instance to either rename itself or fight the YAML duplicate-key error. Pluralizing the package eliminates the conflict at the source and makes it obvious from the name that the package is a namespace, not a single thing. |

##### plural-category-packages

Category packages using plural kebab-case names, leaving the singular form free for the classes and instances they host

- **Value:** protocols, stewards, people, formats, code-grammars

##### singular-instance-package

A specific-instance package named after the thing it describes, with a longer descriptive kebab-case instance name to avoid the duplicate-key collision

- **Value:** canonical-form (package) + canonical-form-spec (instance)

##### core-rdf-package

Core RDF vocabulary using hyphen notation

- **Value:** core-rdf

##### uppercase-package

Invalid - contains uppercase letters. Must use lowercase only

- **Value:** MyPackage

##### singular-category-package

Invalid - singular category package shadows the class and forces every consuming instance to work around a name collision

- **Value:** protocol (package that defines the Protocol class)

##### colliding-instance-name

Invalid - the package declaration and the instance both parse as the top-level YAML key "canonical-form", which is a duplicate key error

- **Value:** canonical-form package + canonical-form instance

<!-- LookRenderer.Details: no properties -->

### Resource Naming

Distinct casing conventions per entity role make role immediately obvious and align with code generation

**Has Recommended Rule**

| Text | Rationale |
| --- | --- |
| Kanonak uses three naming conventions based on entity role: classes use PascalCase (Person, OrderStatus), instances use kebab-case (romeo-montague, key-2026-03), and properties use camelCase (subClassOf, hasAddress). This casing rule applies to every instance, including inline dict-keyed embedded instances such as the Convention, Rule, and Example entries inside a Protocol. | Distinct casing per role makes it immediately obvious whether an entity is a type definition (PascalCase), a data instance (kebab-case), or a property (camelCase). This improves readability, prevents confusion, and aligns with code generation conventions in target languages. Applying the rule to embedded keys too keeps the rule absolute rather than contextual, so the same entity type always looks the same in YAML no matter how it is authored. |
| Inline dict-keyed embedded instances MUST follow the same kebab-case rule as top-level instances. A Convention key inside hasConvention, a Rule key inside hasRequiredRule, an Example key inside hasValidExample, and so on are all instances of their respective classes - they just happen to be authored inline rather than as top-level SubjectKanonaks - and the casing rule applies identically. | Embedded instances have the same semantic status as top-level instances - the SDK parses them into EmbeddedKanonak nodes that carry statements just like SubjectKanonaks do. Treating them as a stylistic label rather than an instance muddies the casing rule and leads to inconsistent documents where top-level and embedded instances of the same class look different. Holding the line on kebab-case for all instance keys keeps the authoring surface predictable. |
| Resource names SHOULD start with a letter and contain only letters, numbers, hyphens, and underscores | Following naming conventions ensures compatibility with code generation targets and URI construction. Names that violate conventions generate warnings to encourage consistency. |

**Has Forbidden Rule**

| Text | Rationale |
| --- | --- |
| Resource names MUST NOT use reserved RDF/OWL prefixes like 'rdfs:', 'xsd:', 'owl:' - use imports and qualified references instead | Prefixed names (rdfs:Class) are RDF/Turtle syntax, not Kanonak YAML syntax. Kanonak uses imports with aliases for namespace qualification. Prefixes in resource names cause parser errors and violate Kanonak conventions. |

##### pascal-case-classes

PascalCase - used for class (type) definitions

- **Value:** Person, OrderStatus, SigningKey, BlogPost

##### kebab-case-instances

kebab-case - used for instances (data entities), including inline dict-keyed embedded instances

- **Value:** romeo-montague, key-2026-03, commercial-use, alice-johnson

##### camel-case-properties

camelCase - used for property definitions

- **Value:** subClassOf, hasAddress, signingKeyId, characterName

##### embedded-convention-key

Inline dict-keyed Convention instance uses kebab-case exactly like a top-level instance would

- **Value:** hasConvention: uri-structure: pro.summary: ...

##### reserved-rdfs-prefix

Invalid - uses RDF colon prefix syntax (as in rdfs followed by colon followed by Class). Use plain Class with imports, then reference it as rdfs.Class when disambiguation is needed.

- **Value:** rdfs-colon-Class

##### pascal-case-embedded-instance

Invalid - embedded Convention instance keys must be kebab-case. Rename to uri-structure.

- **Value:** hasConvention: UriStructure: pro.summary: ...

<!-- LookRenderer.Details: no properties -->

### Versioning

Versions follow semantic versioning to communicate compatibility and breaking changes

**Has Required Rule**

| Text | Rationale |
| --- | --- |
| Versions MUST follow semantic versioning format major.minor.patch where each component is a non-negative integer, written in digits with no leading zero. A version MUST NOT hold anything else: no pre-release suffix such as \`-alpha\` or \`-rc1\`, no build metadata such as \`+5\`, and no leading \`v\`. | Semantic versioning provides a standard way to communicate backward compatibility and breaking changes to package consumers. It also allows a pre-release suffix and build metadata, which Kanonak leaves out: package managers disagree on whether a range takes a pre-release, so one range would resolve to different versions in each. |
| An implementation MUST read every version whose numbers are each at most 2147483647. It MUST refuse a version holding a larger number that it can't hold exactly, and MUST NOT round it, cap it or read it as any other number. | Languages hold whole numbers of different sizes. One that rounds or caps a large number reads two versions that differ as the same one, so a reference reaches a package its author never named. A refusal says so instead. 2147483647 is the largest 32-bit signed integer, which every common language holds, and the largest NuGet accepts in a version, so a publisher who stays within it is read everywhere. |
| Increment major version when making backward-incompatible changes to the package | Major version increments signal to consumers that manual migration may be required due to breaking changes |
| Increment minor version when adding backward-compatible functionality and patch version for backward-compatible bug fixes | Allows consumers to safely update within the same major version while preventing unexpected breaking changes |
| From 1.0.0, a patch version MUST NOT add, remove, or rename a term (a class, property, enumeration member, or any other resource a consumer can reference) and MUST NOT change a property's kind, domain, or range. A patch carries only changes that leave every term's identity and shape intact, such as labels, comments, documentation, and examples. Adding a term is a minor version. | Readers compare minors, not patches: a schema at 5.1.0 reads data written at 5.1.2. That is sound only if no patch can introduce a term the reader lacks. Holding patches to term-neutral changes is what lets a generated SDK read data from any later patch of the version it was generated from. |
| Below 1.0.0, the minor version is the incompatible line and the patch version carries backward-compatible additions, including new terms. A change that breaks compatibility below 1.0.0 increments the minor. | This matches the caret operator below 1.0.0, which allows only patch updates (see the version-resolution convention). Publishers iterating before 1.0.0 can still add terms without claiming stability. |
| Data whose terms were written at version W of a package MUST be readable by a reader whose schema is at version R of the same package when, and only when, W and R share a major and either the major is at least 1 and R's minor is at least W's, or the major is 0, R's minor equals W's, and R's patch is at least W's. A reader older than the writer is never compatible. | Every reader must give the same answer, because a codec in one language and a codec in another must accept and reject the same data. The relation is implemented once per runtime port as isReadableBy and pinned by shared conformance vectors. It governs reading only. A content hash covers the writer's exact versioned URIs, so recomputing one needs the writer's exact schema version. |

##### standard-semver

Valid semantic version with major 2, minor 1, patch 3

- **Value:** 2.1.3

##### patch-fixes-a-comment

Valid - the patch changes documentation only; every term keeps its identity and shape

- **Value:** 5.1.0 property region, range Region 5.1.1 property region, range Region, comment corrected

##### pre-one-zero-patch-adds-term

Valid - below 1.0.0 the patch carries additions; a reader at 0.5.1 reads data written at 0.5.0

- **Value:** 0.5.0 class Widget 0.5.1 class Widget, property colour added

##### date-as-a-number

Valid - a date of eight digits is under 2147483647, so every implementation reads it

- **Value:** 1.0.20261118

##### missing-patch-with-v-prefix

Invalid - missing patch component and has v prefix. Must be 1.0.0

- **Value:** v1.0

##### pre-release-suffix

Invalid - a version is three numbers and nothing after them, so no `-alpha`, `-rc1` or `+build`. Must be 1.0.0

- **Value:** 1.0.0-rc1

##### large-number-read-as-another

Invalid - a double can't hold the number stated, so the implementation read its neighbour. It must refuse the version

- **Value:** 1.0.9007199254740993 the version stated 1.0.9007199254740992 the version an implementation read

##### patch-adds-term

Invalid - from 1.0.0 adding a term is a minor change. Must be 5.2.0

- **Value:** 5.1.0 class Application 5.1.1 class Application, property region added

##### patch-narrows-range

Invalid - changing a property's range changes its shape; readers of 5.1.0 data would decode it differently. Breaking, so it needs a major version

- **Value:** 5.1.0 property region, range string 5.1.1 property region, range Region

<!-- LookRenderer.Details: no properties -->

### File Naming

Kanonak documents follow a standard file naming pattern for discoverability

**Has Required Rule**

| Text | Rationale |
| --- | --- |
| Kanonak document files MUST be named using the pattern package@version.kan.yml | Standardized file naming enables automatic discovery, prevents conflicts, and makes the namespace structure visible in the file system. The .kan.yml extension distinguishes Kanonak files from other YAML files. |

**Has Recommended Rule**

| Text | Rationale |
| --- | --- |
| Kanonak documents SHOULD be organized in directories matching the publisher name | Directory structure mirrors namespace organization making it easy to locate packages and understand ownership. Publisher directories prevent naming conflicts and enable per-publisher configuration. |

##### core-rdf-file

Correct file naming with publisher directory and version

- **Value:** kanonak.org/core-rdf@1.0.0.kan.yml

##### company-products-file

Company package with semantic version

- **Value:** mycompany.com/products@2.1.3.kan.yml

<!-- LookRenderer.Details: no properties -->

### Import Operators

Import operators, existence, and cycle constraints for package dependencies — and the distinction between a DEPENDENCY and a LINK. An import is schema (a dependency: in the closure, fetched with the document, cycle-checked) unless it is marked `mode: link`, in which case the document merely addresses resources in that package: a link is dereferenced on demand, never enters the closure, is exempt from the cycle rule, and floats to the target's latest version unless pinned with `=`. A reference to a resource is not a dependency on its package.

**Has Required Rule**

| Text | Rationale |
| --- | --- |
| A cross-package reference that is DATA — an object-property value naming an entity in another package, not a class, property, or superclass this document's meaning depends on — MUST be declared with \`mode: link\` when the two packages could otherwise reference each other. Every link MUST dereference: the target package must resolve and must define the named resource, checked one hop out (the target alone, never its closure). | Schema forms a DAG; data forms an arbitrary graph. Treating every reference as a dependency made mutual references (basketball and women's basketball, spouse and spouse, country and capital) an import cycle and made the closure of one entity its whole connected component. Separating the two keeps a render a function of its seed plus its schema, and keeps validation bounded by the document's own links rather than the dataset. |
| Use exact version operator (=) to lock imports to a specific version for reproducible builds | Exact version matching guarantees reproducible builds and prevents unexpected breaking changes from dependency updates |
| All declared imports MUST resolve to existing packages in the repository or package cache | Missing imports break transitive resolution and prevent entity lookup. All dependencies must be available either in local workspace or installed package cache. |
| Package DEPENDENCY imports MUST NOT create circular dependency chains between published packages; links (\`mode: link\`) are not dependency edges and may be mutual | Circular package dependencies (A imports B, B imports A) create unresolvable import cycles that prevent package managers from building dependency graphs. Kanonak handles cycles gracefully at runtime but published packages cannot have circular dependencies. |

**Has Recommended Rule**

| Text | Rationale |
| --- | --- |
| A link SHOULD NOT pin a version: use \`match: \*\` (its natural form) and let the reference float to the target's current line, pinning with \`=\` only when the document genuinely depends on one revision of the linked data. | A data graph refreshes continuously — a weekly regeneration re-versions every linked package — and a pinned link goes stale on every refresh, re-creating through the lock the churn the link was introduced to avoid. Schema pins because a class changing under you matters; data links because the current entity is what a reader wants. |
| A package that names a term whose package depends on it, as a header names \`Package\` when \`Package\`'s package imports that header's package, SHOULD link the term's package with \`=\` at the version whose term it names: \`mode: link\`, so the link adds no dependency edge and makes no cycle (\`import-cycle-rule\`), and \`match: =\`, so the package's text states the version. It is the one link to a class the document's meaning depends on, which \`link-mode-rule\` otherwise keeps for data. It pins, as \`link-version-agnostic-rule\` allows when a document depends on one revision. A version that names such a term with neither an import nor a link, as the versions published before this rule do, is read at whichever version of the term's package the client holds, so its canonical form can't be reproduced from its text alone. Its next version takes the link. | The canonical form names every reference at its version (\`canonical-scalar-representation-rule\`). A term a package names without importing its package has no version in the package's text, so a client stamps it with whichever version it holds, and one version of the package hashes differently from one client to the next. Importing the term's package would make a cycle, so a link is the one way the text can state the version. A published version's bytes never change, so the versions published without the link stay readable, as they're read today. |
| A package that names a term of core-rdf, core-owl or core-kanonak without an alias, such as \`Class\`, \`subClassOf\`, \`label\` or \`Package\`, SHOULD import that term's package, its home, as it imports the package of any other term it names, or link it with \`=\` where the home depends on the package (\`home-link-rule\`). A version that names such a term with neither an import nor a link of its home reads it at the highest version of the home its closure states, and only where its closure states none at whichever version of the home the client holds, when its canonical form can't be reproduced from its text alone. | A built-in term is defined in a package like any other: core-rdf homes \`Class\` and \`label\`, core-owl \`ObjectProperty\`, and core-kanonak \`Package\`. The canonical form names it at a version (\`canonical-scalar-representation-rule\`), and only an import or a link states which (\`stated-version-rule\`). With neither, the highest version of the home the closure states still comes from the text. Only a home outside the closure, as core-kanonak is for core-rdf, core-owl and core-xsd, leaves the client to supply the version (\`home-link-rule\`), and one version of the package hashing differently from one client to the next. |
| Use compatible version operator (~) to allow patch updates within the same minor version | Enables bug fixes and security patches while preventing breaking changes from minor version updates |
| Use major version operator (^) to allow minor and patch updates within the same major version | Follows semantic versioning conventions where breaking changes only occur in major version increments |

**Has Forbidden Rule**

| Text | Rationale |
| --- | --- |
| Avoid any version operator (\*) in production packages as it allows all future versions including breaking changes | Creates unpredictable behavior and can introduce breaking changes without warning or control |

##### exact-operator-example

Locks to exactly version 1.0.0 of core-rdf

- **Value:** core-rdf = 1.0.0

##### compatible-operator-example

Allows versions 1.2.3 through 1.2.x (patch updates only)

- **Value:** core-xsd ~ 1.2.3

##### major-operator-example

Allows versions 2.0.0 through 2.x.x (minor and patch updates within major version 2)

- **Value:** core-owl ^ 2.0.0

##### mutual-data-links

basketball LINKS women's basketball (a data reference, `mode: link`, floating) while women's basketball DEPENDS on basketball (a `subClassOf` — schema, pinned). Two true statements in opposite directions, and no cycle: only the dependency is an edge.

- **Value:** basketball: type: Package publisher: wiki.example version: 0.1.0 imports: - publisher: wiki.example packages: - { package: schema, match: ^, version: 1.0.0, alias: s } - { package: womens-basketball, match: '\*', version: 0.1.0, alias: wb, mode: link } sport: type: rdfs.Class subClassOf: s.Sport s.competitionClass: wb.womens-basketball womens-basketball: type: Package publisher: wiki.example version: 0.1.0 imports: - publisher: wiki.example packages: - { package: schema, match: ^, version: 1.0.0, alias: s } - { package: basketball, match: ^, version: 0.1.0, alias: b } womens-sport: type: rdfs.Class subClassOf: b.sport

##### one-way-dependency

One-way dependency chain - package-b imports package-a; package-a has no imports referencing package-b. No cycle exists.

- **Value:** package-a: type: Package publisher: example.com version: 1.0.0 package-b: type: Package publisher: example.com version: 1.0.0 imports: - publisher: example.com packages: - package: package-a match: ^ version: 1.0.0

##### home-link

core-kanonak imports core-xsd, and core-xsd's header names core-kanonak's `Package`, so core-xsd 1.3.0, the first version to take the link, links core-kanonak at 2.3.0. Its canonical form then names `kanonak.org/core-kanonak@2.3.0/Package` wherever it's computed.

- **Value:** core-xsd: type: Package publisher: kanonak.org version: 1.3.0 imports: - publisher: kanonak.org packages: - { package: core-rdf, match: ^, version: 1.1.0, alias: rdfs } - { package: core-kanonak, match: "=", version: 2.3.0, mode: link }

##### builtin-homes-imported

shapes names `Package`, `Class` and `label`, so it imports their homes, core-kanonak and core-rdf. Its canonical form names `kanonak.org/core-kanonak@2.3.0/Package` and `kanonak.org/core-rdf@1.1.0/Class` wherever it's computed.

- **Value:** shapes: type: Package publisher: example.com version: 1.0.0 imports: - publisher: kanonak.org packages: - { package: core-rdf, match: ^, version: 1.1.0, alias: rdfs } - { package: core-kanonak, match: ^, version: 2.3.0 } Shape: type: Class label: Shape

##### circular-dependency

Invalid - package-a imports package-b and package-b imports package-a. The import graph contains a cycle the resolver cannot break.

- **Value:** package-a: type: Package publisher: example.com version: 1.0.0 imports: - publisher: example.com packages: - package: package-b match: ^ version: 1.0.0 package-b: type: Package publisher: example.com version: 1.0.0 imports: - publisher: example.com packages: - package: package-a match: ^ version: 1.0.0

<!-- LookRenderer.Details: no properties -->

### Version Resolution

What runs, and what validates a version, takes the highest version each import admits, and what identifies a version, its canonical form and hash, reads the versions its text states

**Has Required Rule**

| Text | Rationale |
| --- | --- |
| When resolving an import for what runs, such as installing it, writing a lock, or loading what a package imports to run it, and for validating a version, Kanonak MUST select the highest version that satisfies the version operator constraints. What identifies a version, its canonical form and hash, reads the versions its text states instead (\`stated-version-rule\`). | Automatic version resolution ensures packages get the latest compatible updates while respecting semantic versioning constraints. This enables bug fixes and patches without manual intervention while preventing breaking changes. Validation reads what runs, because a range promises forward compatibility: a version's author writes against the newest version its range admits, so the version is judged against that version, never against its floor. So a version's validation can change when an import publishes, as when a newer minor of one import adds a name another import defines: an unqualified reference to that name then needs the qualified form (\`qualified-disambiguation-rule\`). From 4.8.0 to 4.11.0 validation read the stated versions, and published versions that were right about what they run with failed it. |
| What identifies a version, its canonical form and hash, MUST read each import at the version the import states, whatever its operator, and each of those versions' imports the same way, and MUST resolve nothing. A reference to a term of an imported package names that version. Where a version's closure states one package at several versions, a term the version names from it is read at the version its own import states, or, where it doesn't import that package, at the highest version its closure states, and one package read at several versions is no ambiguity (\`qualified-disambiguation-rule\`). | A hash is a function of a version's text only when it reads nothing that changes after the version is published. Resolving a range reads whatever is newest where and when it runs, so one version hashed differently each time an import published a version its range admits. Read at the stated versions, one version gives one hash, wherever and whenever. The range still says which versions the package may run with, and validation and a lock take the highest of them (\`highest-compatible-rule\`). The rule governs a version's identity only: code generated from a version may be made against the closure the version resolved when it was published, recorded once. |
| For major version 0 (pre-1.0), the caret operator (^) MUST behave like tilde (~), allowing only patch updates | Semantic versioning treats 0.x.y as unstable where breaking changes can occur in minor versions. Caret operator for ^0.x.y allows only patches (0.x.z) to prevent unexpected breaking changes during pre-release development. |

**Has Recommended Rule**

| Text | Rationale |
| --- | --- |
| A version SHOULD state, for each import, a floor that defines every term it names from that package, and a floor its publisher serves. A validator SHOULD warn where it doesn't, naming each term, the floor, and the version read, or the floor that isn't served. Such a version is still valid, since it validates against the highest version its range admits (\`highest-compatible-rule\`). | The hash reads the stated floor (\`stated-version-rule\`), so a term the floor doesn't define, or a floor nobody serves, is outside what the version's identity can reach, though everything that runs it reads a version that has it. A published version's bytes never change, so the fix is the package's next version, with its floor raised to what it uses, as \`kanonak upgrade\` does. |
| A publisher's kanonak.lock, its versions resource at its \`versions\_url\_template\` (publisher-discovery), SHOULD list, for each package, the newest version of each of its minor lines, newest first, each with its \`resolved\` URL and its sha256 \`integrity\`, as the entry's pinned version has them. | highest-compatible-rule says which version a client takes, but not where it finds the versions to choose from. The newest version of a minor line is the most any operator can take within it, so the lines hold every version a range can resolve to: \`^\` takes the highest line in its major, \`~\` the line of its minor, and \`\*\` the pinned version. An \`=\` import that names a line's version takes it from the line as well. One that names an older patch, such as \`= 2.0.1\` where its line is 2.0.3, names a version the lines don't list, and resolves as it does from a lock without lines. With the lines a range resolves from the lock even below the package's newest major, and the bytes of the version it takes are checked against that line's integrity. A lock without lines stays conformant, but a range its pinned version does not satisfy cannot resolve from it. |

##### lock-lines-resolution

A publisher's lock lists the newest version of each of a package's minor lines. Each import selects the highest line its operator accepts, including 1.1.4 for a caret range below the pinned 2.1.0, and the client checks the bytes it fetches from that line's `resolved` URL against its integrity.

- **Value:** The entry example.com's kanonak.lock gives one of its packages: example.com/shapes: version: 2.1.0 resolved: https://example.com/shapes/2.1.0.kan.yml integrity: sha256:… dependencies: {} lines: - version: 2.1.0 resolved: https://example.com/shapes/2.1.0.kan.yml integrity: sha256:… - version: 2.0.3 resolved: https://example.com/shapes/2.0.3.kan.yml integrity: sha256:… - version: 1.1.4 resolved: https://example.com/shapes/1.1.4.kan.yml integrity: sha256:… - version: 1.0.2 resolved: https://example.com/shapes/1.0.2.kan.yml integrity: sha256:… Import: "shapes ^ 1.0.0" Selected: 1.1.4 (the highest line in major 1) Import: "shapes ~ 1.0.0" Selected: 1.0.2 (the line of minor 1.0) Import: "shapes \* 1.0.0" Selected: 2.1.0 (the pinned version) Import: "shapes = 2.0.3" Selected: 2.0.3 (the version that heads its line)

##### tilde-resolution

Version resolution selects 1.2.5 as the highest version satisfying the tilde constraint - patch updates only within minor version 1.2

- **Value:** Import: "core-xsd ~ 1.2.3" Available: 1.2.1, 1.2.5, 1.3.0, 2.0.0 Constraints: MinVersion=1.2.3, MaxVersion=1.2.999 Selected: 1.2.5 (highest in compatible range)

##### stated-version-reading

A lock and a validation take the highest version the range admits. The hash reads the version the import states, so it doesn't move when units publishes a newer version.

- **Value:** example.com/shapes 2.1.0 imports "units ^ 1.2.0", and units 1.4.0 is the newest version published. Running shapes 2.1.0: a lock takes units 1.4.0, the highest ^ 1.2.0 admits Validating shapes 2.1.0: reads units 1.4.0, as running it does Hashing shapes 2.1.0: its form names example.com/units@1.2.0/metre, before and after units 1.3.0 and 1.4.0 are published

##### term-newer-than-floor

Valid - validation reads units 1.3.0, the highest ^ 1.2.0 admits, which defines kelvin. A validator warns that the floor, 1.2.0, doesn't define it (`floor-states-what-it-uses-rule`), and the package's next version raises the floor to 1.3.0.

- **Value:** example.com/shapes 2.2.0 imports "units ^ 1.2.0" and names units.kelvin, which units added in 1.3.0. units 1.3.0 is served.

##### forward-compatible-validation

Valid - a range promises forward compatibility, so a version written against the newest version its range admits validates against it, wherever that version is served. Read at its floor, 2.0.0, lux would not resolve, though nothing the version runs with lacks it.

- **Value:** example.com/gauges 1.0.0 imports "units ^ 2.0.0" and names units.lux, which units added in 2.3.0. units 2.0.0 and 2.3.0 are served. Validating gauges 1.0.0: reads units 2.3.0, and lux resolves

<!-- LookRenderer.Details: no properties -->

### YAML Parsing

Kanonak YAML parsing preserves types and detects structural errors

**Has Required Rule**

| Text | Rationale |
| --- | --- |
| Kanonak YAML parsers MUST preserve primitive types (integer, boolean, string) from YAML into the Kanonak object model | Type preservation ensures that integer values remain integers, booleans remain booleans, and strings remain strings through the parse-serialize round-trip. This maintains semantic meaning and enables accurate code generation. |
| Kanonak YAML parsers MUST detect and report duplicate keys with line and column information | Duplicate keys in YAML are ambiguous and indicate authoring errors. Early detection with precise location information helps users quickly fix structural problems before semantic validation. |
| Kanonak YAML parsers MUST strip UTF-8 BOM (Byte Order Mark) if present for cross-platform compatibility | Windows editors may add UTF-8 BOM at file start. Stripping BOM ensures files created on Windows parse correctly on Linux/Mac and vice versa, enabling seamless cross-platform collaboration. |

##### primitive-types-preserved

After parsing, age remains an integer (not the string "30"), isActive remains a boolean (not the string "true"), and name is a string. Primitive types round-trip through the Kanonak object model without coercion.

- **Value:** age: 30 isActive: true name: "Alice"

##### duplicate-key

Invalid - the key 'name' is declared twice on Person. The parser reports a duplicate-key error with the line and column of the second declaration.

- **Value:** Person: name: "Alice" name: "Bob"

<!-- LookRenderer.Details: no properties -->

### Package Structure

Every Kanonak document declares exactly one package with required metadata

**Has Required Rule**

| Text | Rationale |
| --- | --- |
| Every Kanonak document MUST contain exactly one Package declaration (a resource with type Package) | The Package declaration provides essential metadata (publisher, version) needed for namespace resolution and dependency management. Without it, the document cannot participate in the Kanonak ecosystem. |
| Package declarations MUST include 'publisher' and 'version' properties, and import entries MUST have valid publisher, package, match, and version fields | Publisher and version are required to construct the namespace URI. Import entries must be well-formed to enable dependency resolution. |

##### minimal-package

Correct package declaration with type, publisher, and version

- **Value:** core-rdf: type: Package publisher: kanonak.org version: 1.0.0

##### no-package-declaration

Invalid - the document declares a Person Class but no Package resource. Without a Package declaration the document has no namespace URI and cannot participate in the Kanonak ecosystem.

- **Value:** Person: type: Class

<!-- LookRenderer.Details: no properties -->

### Type System

Rules governing how entities declare their type and how properties declare their range

**Has Required Rule**

| Text | Rationale |
| --- | --- |
| Top-level entities MUST have a 'type' property declaring what kind of entity they are | Top-level entities need explicit type declaration to enable type checking, validation, and code generation. Unlike embedded objects, top-level entities have no parent property whose range can supply a type. |
| ObjectProperty and DatatypeProperty declarations MUST declare a 'range' specifying the type of values | The range defines what values are valid for a property. Without range, type checking is impossible and the property's purpose is unclear. Range is required for both datatype properties (e.g., string, integer) and object properties (e.g., Person, Address). |
| When using XSD datatypes (string, integer, boolean, etc.) as property ranges, the core-xsd package MUST be imported | XSD datatypes are defined in the core-xsd package. Without importing it, the type resolver cannot verify that range references point to valid datatypes. |
| All classes referenced in 'type' properties MUST be defined in the current namespace or imported packages | Using an undefined class as a type creates entities with unknown structure. The validator ensures every type reference resolves to an actual Class definition. |

**Has Recommended Rule**

| Text | Rationale |
| --- | --- |
| Properties SHOULD use specific types (DatatypeProperty or ObjectProperty) instead of generic 'Property' | Generic Property type provides no semantic information about whether the property holds literal values or entity references. Using specific types enables better validation, code generation, and tooling support. |

##### top-level-with-type

Top-level entity with explicit type declaration

- **Value:** romeo-montague: type: Character characterName: "Romeo"

##### datatype-property-with-range

Property with specific DatatypeProperty type and declared range

- **Value:** name: type: DatatypeProperty domain: Person range: string

##### top-level-missing-type

Invalid - top-level entity has no type property

- **Value:** romeo-montague: characterName: "Romeo"

##### property-missing-range

Invalid - property has no range declaration

- **Value:** name: type: DatatypeProperty domain: Person

<!-- LookRenderer.Details: no properties -->

### Embedding

When to model data as an embedded object versus a named top-level entity

**Has Recommended Rule**

| Text | Rationale |
| --- | --- |
| Use embedded objects for data that is tightly coupled to its parent, has no need for independent identity, and is not referenced from anywhere else | Embedding reduces naming overhead, makes the ownership relationship explicit in the structure, and accurately maps to RDF blank nodes - which represent resources without global identity. Promoting such data to a named top-level entity creates URIs that will never be referenced, cluttering the namespace. |
| Use named top-level entities for data that needs a stable identity, is referenced from multiple places, or represents a significant concept with an independent lifecycle | Named entities receive a globally unique URI (publisher/package@version/name) that enables cross-document references, stable citation, and independent versioning. Any data that tooling or other entities need to point to must be named so that the pointer is well-defined. |
| An embedded object SHOULD NOT declare an explicit 'type' property when the type would equal the parent property's range — let the range supply the type implicitly | When the embedded type matches what the parent property's range already specifies, the explicit type adds nothing beyond visual noise. Omitting it keeps documents shorter, makes the common case the default, and signals that explicit type declarations on embeddeds carry meaning - they only appear when narrowing the range to a more specific subclass. A reader who sees 'type:' on an embedded immediately knows it's communicating a non-default subtype. |

**Has Forbidden Rule**

| Text | Rationale |
| --- | --- |
| When an embedded object declares an explicit 'type' property, that type MUST be a subclass of (or equal to) the parent property's range | A declared type that is not a subclass of the parent's range is a contradiction - the parent property says "this slot holds Conditions" and the declared type says "this is not a Condition." Permitting it would silently break range-based reasoning, type checking, and code generation. Restricting declared types to range subclasses preserves the inference model while still allowing tagged-union / discriminated-union authoring with proper OWL subclass semantics (for example, declaring 'type' as 'OrCondition' on an embedded under a property whose range is 'Condition'). |

##### embedded-coupled-address

Address is embedded because it is owned by alice and never referenced elsewhere - becomes an RDF blank node. The embedded inherits its type from the parent property's range, so no 'type:' is needed.

- **Value:** alice: type: Person hasAddress: street: "123 Main St" city: "Springfield"

##### embedded-with-narrowing-type

The 'condition' property's range is 'Condition'. Each embedded declares a type that is a strict subclass of 'Condition' (OrCondition, ThresholdCondition, EventCondition all subClassOf Condition), which narrows the range to a specific variant. This is the canonical tagged-union authoring form - explicit types appear precisely where the variant matters.

- **Value:** wrapper: type: Wrapper condition: type: OrCondition operands: - type: ThresholdCondition observable: temperature threshold: 90 - type: EventCondition event: sensor-fault

##### named-shared-address

Headquarters is named because multiple employees reference the same address and the entity has identity beyond any single parent

- **Value:** acme-headquarters: type: Address street: "1 Acme Plaza" city: "Metropolis" alice: type: Employee worksAt: acme-headquarters bob: type: Employee worksAt: acme-headquarters

##### non-subclass-embedded-type

Forbidden - the 'condition' property's range is 'Condition', so the embedded's declared type must be Condition or a subclass thereof. Person is unrelated to the Condition hierarchy, so this is a range violation that breaks type checking.

- **Value:** wrapper: type: Wrapper condition: type: Person name: Alice

##### redundant-embedded-type

Discouraged - the 'hasAddress' property's range is already 'Address', so declaring 'type' as 'Address' on the embedded is redundant. Not a hard error - the document is still semantically valid - but a reader is left wondering what the type was meant to communicate. Drop the line so the type is inferred implicitly.

- **Value:** alice: type: Person hasAddress: type: Address street: "123 Main St"

<!-- LookRenderer.Details: no properties -->

### Structured Values

A literal that means nothing without a companion value, such as text without its language, is a structured value: an embedded value of its datatype's fields, with no identity of its own, hashed by its content

**Has Required Rule**

| Text | Rationale |
| --- | --- |
| A datatype that a property declares as its domain is a structured datatype, and the properties that declare it are its fields. A value of a structured datatype MUST be written as an embedded value of its fields, which takes its type from its property's range, or from an explicit 'type' that narrows the range. | Some literals are meaningless alone: text without its language, an amount without its unit. Written as the embedded value the parser already reads, such a value needs no syntax of its own, its fields are checked as any embedded value's are, and the canonical form hashes it by its content, as it hashes every unnamed embedded value, so two equal values are one value wherever they appear. Declaring the fields is what makes a datatype structured, so a new structured datatype is a declaration, not a change to the protocol or its tools. |
| Text in a language MUST be written as a value of rdf:langString: its lexicalForm, the text, and its language, a reference to a registered language tag, both declared by kanonak.org/language-tag. Under a property whose range is rdfs:Literal, such as label and comment, the value declares 'type: rdfs.langString'. Under a property whose range is rdf:langString, it needs no type. | RDF's language-tagged literal was always a pair of text and tag. As a scalar it has no slot for the tag, so two strings differing only by language would hash the same, and canonical-form's langString carrier refuses a scalar for that reason. As an embedded value the tag is part of the content the hash covers. The tag is a reference, not a string, because tags change: the registry deprecates a code and names its replacement (iw for he), and a tag that is not registered fails to resolve instead of being kept. A tag the registry holds only as subtags, such as zh-TW, is declared in the document's own package, composed from the registry's subtags. |
| Every datatype is a subclass of rdfs:Literal, as RDF Schema states for every rdfs:Datatype, so an embedded value whose 'type' is a datatype narrows a Literal range. | embedded-type-must-narrow-range-rule asks that an explicit type be the range or a subclass of it. A tagged label's type is rdf:langString under label's range rdfs:Literal, and RDF Schema's own entailment makes the one a subclass of the other, so no package has to restate it for each datatype. |

**Has Recommended Rule**

| Text | Rationale |
| --- | --- |
| Text that is in no particular language, such as a proper name, a code or an identifier, SHOULD stay a plain scalar, and a resource MAY carry plain and tagged labels together. | Every published package labels its terms with plain strings, and most names have no language to tag. A tag is added where the text is in a language, and a plain label keeps meaning what it always meant: label is multi-valued, as in RDF. |

**Has Forbidden Rule**

| Text | Rationale |
| --- | --- |
| A scalar MUST NOT be written where a structured datatype's value belongs, and a map MUST NOT be written where any other datatype's value belongs. Each is an error, and is never dropped or read as the other. | Before structured values, a single map under a datatype property was dropped without a word, so the document validated while its hash covered less than it said. Refusing both mismatches keeps what a document says and what is hashed the same. |

##### tagged-labels

A plain label beside two language strings. lang is a link import of codes.kanonak.org/language-tags, so each language is a versionless reference to a registered tag, and a new revision of the registry changes no hash. label's range is rdfs:Literal, so each language string declares its type.

- **Value:** albert-einstein: type: rdfs.Resource rdfs.label: - Albert Einstein - { type: rdfs.langString, lexicalForm: Albert Einstein, language: lang.de } - { type: rdfs.langString, lexicalForm: Альберт Эйнштейн, language: lang.ru }

##### langstring-range

A property whose range is rdf:langString takes a language string with no type, since its range supplies the type.

- **Value:** motto: type: owl.DatatypeProperty rdfs.range: rdfs.langString albert-einstein: type: rdfs.Resource motto: lexicalForm: Phantasie ist wichtiger als Wissen. language: lang.de

##### scalar-language-string

Invalid - motto's range is rdf:langString, a structured datatype, and a scalar has no place for the language.

- **Value:** albert-einstein: type: rdfs.Resource motto: Phantasie ist wichtiger als Wissen.

##### map-under-a-string

Invalid - a map under label must declare a structured datatype as its type, here rdfs.langString. Without one its type is label's range, rdfs:Literal, whose values are scalars.

- **Value:** albert-einstein: type: rdfs.Resource rdfs.label: lexicalForm: Albert Einstein language: lang.de

<!-- LookRenderer.Details: no properties -->

### Numbers in JSON

JSON that carries a value of an integer or decimal datatype, as a codec or a typed binding reads and writes it, carries a wide integer and a decimal as a string of its digits, so a reader in any language gets the value exactly

**Has Required Rule**

| Text | Rationale |
| --- | --- |
| A value of \`xsd:integer\`, \`xsd:nonNegativeInteger\`, \`xsd:positiveInteger\`, \`xsd:nonPositiveInteger\`, \`xsd:negativeInteger\`, \`xsd:long\` or \`xsd:unsignedLong\` MUST be written in JSON as a string holding its canonical lexical form. A reader MUST accept a string holding a lexical form of the datatype, and a JSON number whose value is a whole number of magnitude at most 2^53 − 1 (9007199254740991). It MUST refuse any other JSON number for these datatypes, and a value outside the datatype's range. | These datatypes hold values past 2^53, and many JSON readers, JavaScript's JSON.parse among them, read every number as an IEEE double, which rounds an integer past 2^53 without a word. Once a value is rounded, nothing afterwards can tell. A string carries every value exactly in every language, as I-JSON recommends for a number a double can't hold. Up to 2^53 − 1 a double holds every whole number exactly, so a reader can still take a JSON number there. Neither form changes a value's identity, which is its carrier and its canonical lexical form. |
| A value of \`xsd:decimal\` MUST be written in JSON as a string holding its canonical lexical form. A reader MUST accept a string holding a lexical form of the datatype, and MUST refuse a JSON number. | A decimal's digits are its value, and a double holds few decimals exactly: 0.1 isn't one of them. A reader can't tell whether a JSON number was rounded before it saw it, so it accepts only a string, whose digits are the value. |
| A value of \`xsd:int\`, \`xsd:short\`, \`xsd:byte\`, \`xsd:unsignedInt\`, \`xsd:unsignedShort\` or \`xsd:unsignedByte\` MUST be written in JSON as a number, and read from a number. | Every value of these datatypes is a whole number a double holds exactly, so a JSON number carries it exactly in every language. |

##### wide-values-as-strings

Valid - where population's range is xsd:integer and balance's is xsd:decimal, each is written as a string of its digits, so a reader in any language gets both exactly.

- **Value:** {"population": "9007199254740993", "balance": "-7.001"}

##### small-integer-as-number

Valid for a reader - a whole number within 2^53 − 1 given as a JSON number for an xsd:integer is accepted. A writer still writes "42".

- **Value:** {"population": 42}

##### narrow-integer-as-number

Valid - where retries' range is xsd:int, its value is a JSON number.

- **Value:** {"retries": 3}

##### wide-integer-as-number

Invalid - a reader refuses it. Past 2^53 − 1 a JSON number may already have been rounded (JavaScript's JSON.parse reads this one as 9007199254740992), and nothing afterwards can tell.

- **Value:** {"population": 9007199254740993}

##### decimal-as-number

Invalid - a reader refuses a JSON number for an xsd:decimal, whatever its value.

- **Value:** {"balance": -7.001}

- **Informed By:** [RFC 7493: The I-JSON Message Format](kanonak-protocol.ijson-rfc-7493)

### References

Rules for resolving entity references across namespaces, including shadowing and disambiguation

**Has Required Rule**

| Text | Rationale |
| --- | --- |
| ObjectProperty values MUST reference entities that exist in the current namespace or imports (including transitive imports) | Broken references create semantic gaps where data points to non-existent entities. This prevents typos, missing imports, and data integrity issues. All references must resolve to actual entities. |
| When the same name exists in both the local namespace and an imported namespace, unqualified references MUST resolve to the local definition (local shadowing) | Local shadowing allows intentional overriding, enables namespace-specific customizations, and prevents breaking changes when dependencies add new entities with colliding names. |
| When multiple imported packages define entities with the same name, references MUST use qualified syntax (alias.name) to disambiguate | Ambiguous references make it impossible to determine which entity is intended. Qualified references (pkg.Entity) explicitly specify the source package, preventing confusion and ensuring correct type resolution. |
| An ObjectProperty value MUST reference a resource of the property's range: one of the resource's declared types MUST be the range, a subclass of it, or a subclass of a member of the range's owl:unionOf. A resource that is a class is also in range where the class itself is one of those, since it names a kind of the range. rdfs:Resource admits any resource, and owl:Thing any individual, as OWL makes every individual a Thing. A range that is rdf:List or rdfs:Container describes the collection rather than its members, and an untyped resource takes its type from the range. | The range defines what values are valid for a property (property-range-required-rule), and an embedded value is already held to it (embedded-type-must-narrow-range-rule). A reference to a resource of another class contradicts the range the same way, and nothing else catches it: a property ranged at a thesis class, referencing an evidence resource, otherwise validates clean. A property whose values are kinds of a class, such as the kinds of message something sends, is ranged at that class and names its subclasses. Their declared type is rdfs:Class, which no such range admits, so a class is also in range by what it is a subclass of, while a property ranged at rdfs:Class still admits any class by its declared type. It was a SHOULD until 5.0.0, while published versions referenced outside their ranges, and a validator warned. |

##### local-reference

Reference to a locally defined entity

- **Value:** verona-city: type: City romeo: type: Character livesIn: verona-city

##### qualified-reference

Qualified reference disambiguates between packages that both define Resource

- **Value:** myEntity: type: pkgA.Resource

##### class-in-range

A class as a value names a kind of the range. Notice is a subclass of Message, so it's in sends' range, though its declared type is rdfs.Class.

- **Value:** sends: type: ObjectProperty range: Message Notice: type: rdfs.Class subClassOf: Message mailer: type: Service sends: Notice

##### broken-reference

Invalid - romeo.livesIn references verona-city, but no entity named verona-city is defined in this document or any imported package. The validator reports an unresolved-reference error.

- **Value:** romeo: type: Character livesIn: verona-city

##### reference-out-of-range

Not recommended - forThesis's range is Thesis, and fomc-hold is an Evidence, which is not a Thesis or a subclass of it. A validator warns, naming the property, the range and the resource's type.

- **Value:** forThesis: type: ObjectProperty range: Thesis fomc-hold: type: Evidence alignment: type: Alignment forThesis: fomc-hold

##### class-out-of-range

Not recommended - Service is a class that is neither Message nor a subclass of it. A validator warns, naming the property, the range and the class.

- **Value:** sends: type: ObjectProperty range: Message mailer: type: Service sends: Service

<!-- LookRenderer.Details: no properties -->

### Hierarchy

Class and property hierarchies must be acyclic and reference their own kind

**Has Required Rule**

| Text | Rationale |
| --- | --- |
| Class inheritance (subClassOf) MUST NOT create circular chains | Circular inheritance (A subClassOf B subClassOf A) is logically impossible and breaks reasoning systems. Class hierarchies must form directed acyclic graphs where every class has a finite path to the root Resource class. |
| The subClassOf property MUST reference an entity that is itself a Class | subClassOf establishes inheritance between classes. Referencing a non-class entity (like a property or instance) is semantically invalid and breaks type system integrity. |
| Property inheritance (subPropertyOf) MUST NOT create circular chains | Circular property inheritance (A subPropertyOf B subPropertyOf A) is logically impossible. Property hierarchies must form directed acyclic graphs. |
| The subPropertyOf property MUST reference an entity that is itself a Property | subPropertyOf establishes inheritance between properties. Referencing a non-property entity (like a Class or instance) is semantically invalid. |

##### linear-class-hierarchy

Correct linear class hierarchy with no cycles

- **Value:** Person: type: Class Character: type: Class subClassOf: Person

##### circular-class-hierarchy

Invalid - Character and Hero reference each other creating a cycle

- **Value:** Character: type: Class subClassOf: Hero Hero: type: Class subClassOf: Character

##### sub-class-of-property

Invalid - subClassOf must reference a Class, not a Property

- **Value:** name: type: DatatypeProperty Character: type: Class subClassOf: name

<!-- LookRenderer.Details: no properties -->

### Open-World Augmentation

Any Kanonak package may assert statements about any entity defined in any other package, by referencing the entity through an aliased name in the augmenting document's body. The parser merges all statements about the same canonical URI into one Subject, just as RDF specifies for IRI assertions across documents.

**Has Required Rule**

| Text | Rationale |
| --- | --- |
| When two or more packages declare entities whose canonical URI (publisher + package + version + local name) is the same, the parser MUST merge their statements into a single SubjectKanonak. Conflicting statements (different objects for the same predicate) MUST coexist; consumers handle precedence by load order or explicit declaration. | RDF semantics are open-world by design. Forcing all statements about a class to live in its defining package would make publisher augmentation impossible and force every cross-cutting concern (universal renderers, peer observations, federated annotations) into a fork-and-bump of the upstream package. Open-world merge unblocks the polymorphic-derivation pattern where universal defaults live in their own package without touching core. |

**Has Recommended Rule**

| Text | Rationale |
| --- | --- |
| When you need to add statements to an upstream class (e.g. attaching a default renderer, a peer annotation, a commercial extension), prefer declaring those statements in your own package by referencing the class via an aliased name (rdfs.Resource, pro.Protocol) rather than forking the upstream package and editing it. | Augmentation keeps your concerns in your namespace, preserves upstream version pinning, and composes with other publishers' augmentations. Forking decouples you from upstream updates and forces coordination on every release. |

##### augment-rdfs-resource

Augmenting rdfs.Resource (defined in core-rdf) with a derivations property from a separate package. No 'type:' is asserted on rdfs.Resource here — this is augmentation, not redefinition. The parser merges these statements with the original definition in core-rdf because both resolve to the same canonical URI: kanonak.org/core-rdf@1.0.0/Resource. The alias prefix rdfs. resolves through the document's imports; the entity name rdfs.Resource canonicalizes to the same URI as core-rdf's own declaration; merge happens at parse time.

- **Value:** universal-derivations: type: Package publisher: kanonak.org version: 1.0.0 imports: - publisher: kanonak.org packages: - package: core-rdf match: ^ version: 1.0.0 alias: rdfs - package: derivation match: ^ version: 1.0.0 alias: derivation rdfs.Resource: derivation.derivations: - format: html transformation: any-resource-to-html

<!-- LookRenderer.Details: no properties -->

### Package Partitioning

Large datasets SHOULD be partitioned across multiple packages along a stable, immutable axis (alphabetic bucket of an immutable identifier, year, geographic region of origin) rather than published as a single oversized package or accessed through any runtime paging / query primitive. A dedicated schema package holds class definitions; separate partition packages hold instance data. The open-world parser merges them into one logical graph at load time, so consumers load only the partitions they need without losing the schema contract.

**Has Recommended Rule**

| Text | Rationale |
| --- | --- |
| Class definitions (the ontology — Class, ObjectProperty, DatatypeProperty declarations) SHOULD live in a dedicated schema package. Instance data SHOULD live in separate partition packages that import the schema and assert instances of its classes. The two have very different lifecycles and SHOULD version independently. | A class definition changes when the model evolves (rare); instance data churns continuously as the world it describes changes. Bundling them forces every data update to ship a new schema version too, which is noisy and breaks consumer pinning. Separating them lets each evolve at its own pace, lets multiple partition packages coexist against the same schema, and aligns with the open-world model — the schema is the contract; partitions are participants. The pattern composes with derivation bindings: derivations declared on the schema's classes apply automatically to every instance in every partition. A package may legitimately mix both (e.g. a vocabulary that defines classes plus a small set of canonical instances), but at scale the separation pays off. |
| When a dataset would exceed roughly a few thousand instances or a few megabytes as a single package, partition it across multiple packages named after the partition value (employees-a, employees-b, ...; stocks-2024, stocks-2025; customers-us, customers-eu). Consumers load only the partitions they need; partitioning at the package layer replaces any need for runtime pagination, filtering, or query primitives. | Static hosting (GitHub Pages, S3, IPFS) cannot execute runtime queries; any pagination scheme requiring server-side execution would foreclose those publishers from the protocol. Partitioning at the package level is the protocol's pagination — each partition is addressable by URL via the canonical convention, cacheable independently, and version-bumpable on its own cadence. Consumers traverse the graph by loading partitions as the navigation crosses them, never by issuing queries against publisher infrastructure. |
| The partition axis SHOULD be an immutable attribute of the data (alphabetic bucket of an immutable identifier, year of creation, geographic region of origin, hash bucket of a stable ID). Do NOT partition on attributes that change over the data's lifetime (current employer, current owner, current status, current team). | URI stability is the protocol's foundational guarantee (see uri-structure). A resource's URI includes its package name; moving an instance between partitions changes its URI; downstream references break. Stable axes prevent this. For datasets without any naturally stable axis, partition by an immutable surrogate — hash bucket of a stable identifier, year of creation, immutable region of origin. The cost of choosing the wrong axis is paid forever in broken cross-package references. |
| A publisher MAY ship a small index package (e.g. employees-index@1.0.0) that enumerates the partition packages comprising a logical dataset. Consumers and the Kanonak Browser can use the manifest for partition discovery and faceted navigation. The manifest is purely additive — partitions remain self-contained and usable without it. | Partitions work standalone (a consumer who knows which partition contains the data they want loads it directly). But cross-partition discovery — "what partitions of the employees dataset exist?" — requires either a directory listing convention (publisher cooperation, not always available) or an explicit manifest. Manifests are the cleaner answer and stay an opt-in publisher curation choice rather than a protocol requirement. |

**Has Forbidden Rule**

| Text | Rationale |
| --- | --- |
| The Kanonak protocol MUST NOT introduce a runtime query, paging, or filtering primitive — no Collection class with pageSize, no $filter URL convention, no built-in SPARQL endpoint contract. Cross-resource access at scale is solved by package partitioning, which works on dumb static hosting. | A runtime query primitive would couple the protocol to publisher-side execution, foreclose static hosting, and introduce every server-side complexity (rate limiting, federation, indexing, search) the protocol exists to avoid. Static partitioning solves the same access pattern with zero server requirements. Individual publishers MAY offer query layers ON TOP of Kanonak as opt-in services (their own SPARQL or GraphQL endpoint over their data, for example), but those are publisher infrastructure decisions, not protocol contracts. Tools across the ecosystem can rely on packages being addressable as static files forever. |

##### schema-package

Schema package — defines the Employee class and its properties. Bumped only when the model evolves (rarely). A reader sees that the body declares a Class and DatatypeProperty with no instances, so the package's role as the schema/ontology layer is self-evident.

- **Value:** employees: type: Package publisher: acme.com version: 1.0.0 imports: - publisher: kanonak.org packages: - package: core-rdf match: ^ version: 1.0.0 alias: rdfs - package: core-xsd match: ^ version: 1.0.0 alias: xsd - package: core-owl match: ^ version: 2.0.0 alias: owl Employee: type: rdfs.Class name: type: owl.DatatypeProperty domain: Employee range: xsd.string

##### partition-package

Partition package — instance data only, surnames starting A. Imports the schema package and asserts instances of e.Employee. A reader sees the import + instance assertions and the role as a partition is self-evident. Bumped as employees in this bucket join, leave, or get edited; independent of the schema's lifecycle and of other partitions (employees-b, employees-c, ...).

- **Value:** employees-a: type: Package publisher: acme.com version: 1.0.0 imports: - publisher: acme.com packages: - package: employees match: ^ version: 1.0.0 alias: e alice-anderson: type: e.Employee e.name: "Alice Anderson" adrian-aoki: type: e.Employee e.name: "Adrian Aoki"

##### time-axis-partitioning

Time-axis partitioning along year-of-occurrence. Year is immutable, so URIs are stable forever. Older partitions stop bumping once their year closes; only the current partition churns. A consumer viewing 2025 data loads stocks@1.0.0 + stocks-2025@1.0.0; nothing else needs to be present. Body of each partition (omitted) holds the year's stock instance data.

- **Value:** stocks: type: Package publisher: acme.com version: 1.0.0 stocks-2024: type: Package publisher: acme.com version: 1.0.0 imports: - publisher: acme.com packages: - package: stocks match: ^ version: 1.0.0 alias: s stocks-2025: type: Package publisher: acme.com version: 1.0.0 imports: - publisher: acme.com packages: - package: stocks match: ^ version: 1.0.0 alias: s

##### monolithic-large-dataset

Wrong at scale - one package mixing the schema (the Employee class) and tens or hundreds of thousands of instances. Forces every consumer to download all instances to read any one. Browsers struggle to load; parsers slow; every change requires republishing the whole graph. Lift the Employee class into a separate schema package and partition the instances into employees-a, employees-b, etc. (Three instances are shown for brevity; the smell appears as N grows.)

- **Value:** employees: type: Package publisher: acme.com version: 1.0.0 Employee: type: rdfs.Class alice-anderson: { type: Employee, name: "Alice Anderson" } bob-anderson: { type: Employee, name: "Bob Anderson" } carlos-cruz: { type: Employee, name: "Carlos Cruz" }

##### partition-by-mutable-attribute

Wrong - department membership changes when employees move between teams. Re-partitioning means changing canonical URIs (alice moves from employees-engineering to employees-marketing → her URI changes → every reference to her elsewhere in the graph breaks). Partition by an immutable attribute (surname-bucket, hire-year, employee-id-hash-bucket) instead; treat current-department as a property on each Employee, not as a partition axis.

- **Value:** employees-engineering: type: Package publisher: acme.com version: 1.0.0 employees-marketing: type: Package publisher: acme.com version: 1.0.0 employees-sales: type: Package publisher: acme.com version: 1.0.0

##### runtime-query-primitive-proposal

Wrong at the protocol level - this would couple every consumer of the Employee class to acme.com's runtime infrastructure. Partition the data into static packages instead. If acme.com wants to offer a faster faceted-query experience over their employees, they can run that as opt-in publisher infrastructure layered ABOVE the partitioned packages, not as a property of the protocol.

- **Value:** Employee: type: rdfs.Class collection: pageSize: 100 queryEndpoint: https://acme.com/employees/query

<!-- LookRenderer.Details: no properties -->

### Documentation in the Graph

YAML comments are invisible to every consumer downstream of the parser — the reasoner, the SDK, transformations, the Kanonak Browser, AI agents querying the graph, derivations. If a Kanonak document needs a comment to explain something, the explanation belongs in the graph instead. Treat the urge to comment as a discipline signal: structure first, then existing annotation properties, then new vocabulary as a last resort.

**Has Recommended Rule**

| Text | Rationale |
| --- | --- |
| Avoid YAML comments (lines starting with \#) in Kanonak documents. When you reach for one, work down this list and stop at the first answer that fits: (1) Trust the structure. Is the information already visible in what you authored — type relationships, naming conventions, imports, statement structure? If yes, delete the comment; the reader can see it. (2) Use existing annotation properties. rdfs.comment, rdfs.label, rdfs.seeAlso, the entity's description field if it has one. The vocabulary for in-graph documentation already exists. (3) Propose new vocabulary — only when (1) and (2) genuinely don't fit. New ontology is the rarest answer, not the first reflex. | Comments leak knowledge into a layer no consumer can see. Every Kanonak tool — validator, reasoner, browser, derivation engine, AI agent, SDK — operates on the parsed graph, not the source YAML. Information left as a comment cannot be validated, reasoned over, derived from, indexed, surfaced in any rendered artifact, or queried by any consumer. The recurring urge to comment is one of the most reliable ontology-gap signals authors have access to; treat it as a prompt to extend the model or trust the structure, not a prompt to write prose the parser will discard. |

##### annotation-on-class

The intended meaning lives on the entity itself via rdfs.comment and rdfs.label. Every consumer of the graph can read these annotations; the SDK exposes them; the Kanonak Browser surfaces them in renderings; AI agents can reason over them.

- **Value:** Person: type: rdfs.Class rdfs.comment: A human being. rdfs.label: Person

##### structure-speaks-for-itself

A package that declares only a Class and no instances is evidently the schema layer for a dataset. No comment is needed to label it as such — the structure already says it. A reader who knows the partitioning convention recognizes the role on sight.

- **Value:** employees: type: Package publisher: acme.com version: 1.0.0 Employee: type: rdfs.Class

##### comment-as-class-documentation

The author wrote a YAML comment above this declaration saying "Person represents a human being." That comment is invisible after parsing — no Kanonak tool can see it. The same information belongs on the entity as rdfs.comment so it lives in the graph.

- **Value:** Person: type: rdfs.Class

##### comment-labels-package-role

The author preceded this with a comment saying "PARTITION package - alphabetic bucket A." That label is exactly what the structure already conveys (the package name is employees-a; the body would import a schema and assert instances). The urge to label reveals laziness, not missing vocabulary; trust the structure.

- **Value:** employees-a: type: Package publisher: acme.com version: 1.0.0

<!-- LookRenderer.Details: no properties -->

### Derivation Bindings

A class declares the transformations that produce its derived artifacts via a `derivations` list. Each Derivation entry binds a (format, variant) pair to a TransformationReference. Discovery walks the class hierarchy bottom-up to find the first matching binding.

**Has Recommended Rule**

| Text | Rationale |
| --- | --- |
| Declare derivation.derivations on the class whose instances should be derivable into a given format. Use named instances of formats.Format and derivation.Variant for the format and variant fields — never magic strings. | Magic strings drift (js vs javascript, csharp vs c-sharp). Named instances are URI-comparable, validate in the type system, and let publishers extend the vocabulary by defining their own format / variant instances without coordinating with anyone. |
| Prefer declaring derivations on the class. Only declare them on a specific instance when that instance needs a shape no other instance of the class wants — a one-off override. | Class-level bindings inherit through subclasses and apply to every instance for free. Per-instance bindings are full replacements (not merges with the class), so an instance that overrides loses access to all the class's other bindings unless it re-declares them. |

<!-- LookRenderer.Details: no properties -->

### Derivation Override Semantics

Override semantics differ by level. Class-hierarchy override merges by (format, variant) key — a subclass overriding html/default keeps its parent's markdown/summary. Per-instance override replaces entirely — an instance that declares its own derivations sees no class-level bindings.

**Has Required Rule**

| Text | Rationale |
| --- | --- |
| When discovery walks the class hierarchy, statements at DIFFERENT classes for the SAME (format, variant) pair are resolved by closest-class-wins (subclass takes precedence over superclass). Statements at DIFFERENT classes for DIFFERENT (format, variant) pairs ALL apply — they merge. | Authors expect inheritance to behave like CSS specificity or method override in OO: a subclass override replaces the specific binding while inheriting the others. The merge-by-key behavior is what makes universal defaults useful — you override what you want to customize, inherit the rest. |
| When an instance declares its own derivations, those REPLACE all class-level bindings for that instance — no merge. Instances that override take full ownership of all (format, variant) pairs they want available. | Instance-level overrides are deliberate "this resource is special" statements. Merging them with class bindings would re-introduce silent fallback behavior and mask which fields the author intended to override at the leaf. Replace semantics align with the no-mocks/no-fallbacks rule — failure to declare a binding is visible, not silently filled. |

<!-- LookRenderer.Details: no properties -->

### Universal Default Derivations

The kanonak.org/universal-derivations@1.0.0 package augments rdfs.Resource with default derivations so EVERY Kanonak resource has at least HTML / Markdown / JSON artifacts available out of the box, without per-publisher action. Publisher classes override per (format, variant) only where they have something domain-specific to say.

**Has Recommended Rule**

| Text | Rationale |
| --- | --- |
| Authors of new classes SHOULD NOT declare derivations for formats covered by universal-derivations (html, markdown, json) unless they have a publisher-specific shape to render. Letting the universal default apply is the path of least surprise — consumers get consistent rendering across publishers. | The Kanonak Browser model is the consumer story: point it at any URI, walk the class hierarchy, find the right derivation, render. Per-class redeclaration of already-universal bindings is noise and divergence; override only when the publisher has earned the right to differ. |
| New publisher vocabulary packages MAY ship without any derivations declarations. Their instances will still render via the universal defaults inherited from rdfs.Resource. Add publisher-specific derivations later as the rendering needs of those instances become clear. | Removes the adoption tax. A publisher who declares a new class today gets HTML / Markdown / JSON renderings for free; they can add domain-specific transformations as a later iteration without blocking initial usability. |

<!-- LookRenderer.Details: no properties -->

### Canonical Structural Hash

A representation-independent SHA-256 hash that identifies a Kanonak package by its semantic content, invariant under YAML styling, resource ordering, comment additions, and any round-trip through alternative serializations. The hash is computed over a deterministic JSON canonicalization of the package's parsed object form — `subjects[]` sorted by canonical URI, `statements[]` within each subject sorted by predicate canonical URI, lists preserved in source order, scalars rendered in a canonical decimal form.

**Has Required Rule**

| Text | Rationale |
| --- | --- |
| The canonical form MUST emit a package's subjects in alphabetical order of their canonical URI \`publisher/package@major.minor.patch/name\`. Authored order in the source file is not part of the hash input. | Two YAMLs that author the same logical package in different declaration order must hash identically. Stable sort by canonical URI is the simplest representation- independent ordering that round-trips across YAML / JSON / DynamoDB without per-format knowledge. |
| Within each subject, the canonical form MUST emit statements in alphabetical order of the predicate's full canonical URI. The local-name portion alone is NOT sufficient — predicates sharing a local name across packages would collide. | Statement order in a Kanonak document carries no semantic weight (statements are unordered triples), so the hash must be invariant under reordering. Sorting by full URI preserves identity uniqueness across the package boundary. |
| List-valued statements (\`ListStatement.object\`) MUST be emitted in source order. Lists are the ONLY position in the canonical form where authored order is part of the hash input. | Lists in Kanonak DO carry semantic order — import lists, ordered timeline entries, imports, derivation cascades, authored sequences. Reordering a list IS a semantic change and must change the hash. Sorting list members would conflate semantically-different packages. |
| Numbers MUST emit in canonical decimal form (no leading zeros except \`0\` itself, no trailing zeros, no negative zero, no scientific notation for magnitudes in the band \[10^-6, 10^21)). Booleans MUST emit as \`true\` / \`false\`. Strings MUST emit as UTF-8 with standard JSON escaping. References MUST emit as the full canonical URI form \`publisher/package@major.minor.patch/name\`. | Scalar representations are where cross-implementation divergence is easiest to slip in (locale-dependent number formatting, alternative JSON escape sequences, abbreviated URI forms). Pinning each scalar to one form makes the hash byte-portable across implementations. |
| YAML \`\#\` comments are not part of the canonical form and therefore not part of the hash. Documentation that needs to survive the hash MUST live in \`rdfs.comment\` (or another statement on the relevant resource). | Comments are invisible to every consumer downstream of the parser. A hash that changed when a comment was added would be unstable under the existing documentation-in-the-graph convention (which already asks authors to lift in-file comments into \`rdfs.comment\`). The two conventions reinforce each other: comments don't survive tooling and don't affect identity. |

**Has Forbidden Rule**

| Text | Rationale |
| --- | --- |
| Implementations MUST NOT use a raw-byte hash of the source YAML as a substitute for the canonical structural hash in any context that crosses representation boundaries (e.g. \`kanonak.lock\` integrity for a package reconstructed from DynamoDB, OCI-style content addressing, cross-publisher signature verification). | Raw-byte hashing ties identity to authoring choices that don't affect meaning, which silently breaks identity the moment a package is round-tripped through a different serialization. The 2.2.0 hash exists to decouple identity from byte representation; reverting to byte hashing reintroduces the problem. |

##### same-package-two-yamls-same-hash

Demonstrates the representation-independence guarantee.

- **Value:** A package authored with resources in alphabetical order and a package authored with the same resources in reverse order produce the same \`sha256:…\` value. Tested in the SDK's canonical-hash test suite ("canonical hash is stable across resource order, statement order, quoting choices, and YAML comments").

##### list-reordering-changes-hash

Demonstrates that list order is preserved (not normalized).

- **Value:** A package with \`items: \[alpha, beta, gamma\]\` and a package with \`items: \[gamma, beta, alpha\]\` produce DIFFERENT hashes — list reordering is a semantic change.

##### yaml-bytes-as-package-hash

The pre-2.2.0 hashing approach in kanonak.lock. Migrated on the next `kanonak install` after consumers adopt 2.2.0.

- **Value:** \`sha256(readFileSync('contacts.kan.yml'))\` — the raw byte digest of the source. Diverges immediately when the package is re-emitted by any tool: a YAML reformat, a DynamoDB seed, even reordering imports for readability.

- **Conforms To:** [RFC 8785: JSON Canonicalization Scheme (JCS)](kanonak-protocol.rfc-8785-jcs)

### URL Hierarchy

Five canonical HTTP URL forms address every browse target on a Kanonak publisher's site. The second path segment's shape determines whether it encodes a version-or-range (semver shape) or a resource name (anything else). The number of digits.parts in a version segment encodes the version-compatibility operator.

**Has Required Rule**

| Text | Rationale |
| --- | --- |
| A Kanonak server MUST recognize and route exactly five URL forms: / → publisher view /{package} → package, any version /{package}/{version-or-range} → package, version-pinned /{package}/{name} → resource, any version /{package}/{version-or-range}/{name} → resource, version-pinned Any other URL shape is a 404 or out-of-scope for the Kanonak content layer (consumers may serve other content at non-Kanonak paths). | The five-form hierarchy mirrors the protocol's three addressable levels (publisher / package / resource) crossed with the two version-handling options (any / pinned). Restricting to these forms gives consumers a deterministic URL parser and prevents publisher-invented routing schemes from diverging across sites. |
| A second path segment whose shape matches \`^\\d+(\\.\\d+){0,2}$\` is a version-or-range; the operator is determined by the number of digits parts: one part (e.g. \`2\`) → operator \`^\` (major-pinned) two parts (e.g. \`2.4\`) → operator \`~\` (minor-pinned) three parts (e.g. \`2.4.6\`) → operator \`=\` (exact) A segment not matching that shape is a resource name. Absent version segment (single-segment package URL, two-segment resource URL) means operator \`\*\` (any). | Reuses the same four version-compatibility operators publishers already learn for \`imports.match\` — one vocabulary across imports and URL rendering. Segment shape encodes intent deterministically so any server's URL parser arrives at the same answer. |

##### package-any-version-example

Package at latest version (operator *)

- **Value:** /snapshot

##### package-major-pinned-example

Latest 2.x.y version of snapshot (operator ^)

- **Value:** /snapshot/2

##### package-minor-pinned-example

Latest 2.4.x version of snapshot (operator ~)

- **Value:** /snapshot/2.4

##### package-exact-example

Exact version (operator =)

- **Value:** /snapshot/2.4.6

##### resource-any-version-example

Resource at latest version of snapshot

- **Value:** /snapshot/view

##### resource-major-pinned-example

Resource at latest 2.x.y version

- **Value:** /snapshot/2/view

<!-- LookRenderer.Details: no properties -->

### Resource Name Not Purely Numeric

Resource names MUST NOT be purely numeric. Required for the URL hierarchy's disambiguation between `/package/2` (a major-pinned package URL) and `/package/some-name` (a resource at latest). Combined with the existing rule that resource names cannot contain periods, all version-shape segments are reserved for the version-or-range role and cannot collide with resource names.

**Has Required Rule**

| Text | Rationale |
| --- | --- |
| A resource's local name (the part after the trailing \`/\` in a Kanonak URI) MUST NOT match the regex \`^\\d+$\`. Names must contain at least one non-digit character. | The URL hierarchy uses single-digit segments to mean "latest of this major version" (e.g. \`/snapshot/2\`). Allowing a resource named \`2\` would create ambiguity with no canonical resolution. |

##### kebab-name-example

Kebab-case name (typical convention)

- **Value:** stagflation-risk

##### camel-name-example

PascalCase class name

- **Value:** ReportSnapshot

##### suffix-digits-example

Name containing digits — allowed; only purely-numeric names are rejected

- **Value:** snapshot-v2

##### pure-digit-name-example

Rejected — matches `^\d+$`

- **Value:** 42

##### multi-digit-name-example

Rejected — year-as-name collides with major-version URL shape

- **Value:** 2024

<!-- LookRenderer.Details: no properties -->

### Format Latest-URL Behavior

Every Format declares whether a server should `serve` the latest content directly at a latest-form URL or `redirect` (302) to the pinned URL. Human-facing formats (HTML, SVG, stylesheet) serve directly so users can bookmark and share; machine-facing formats (Markdown, JSON, YAML, programming languages) redirect so automated consumers know exactly which version they fetched.

**Has Required Rule**

| Text | Rationale |
| --- | --- |
| Every Format instance MUST declare a \`latestUrlBehavior\` value of either \`formats.serve\` or \`formats.redirect\`. New publisher-defined Format instances must choose one; there is no implicit default. | Content-aware URL behavior is the protocol's responsibility — each publisher reinventing it leads to inconsistent client experience. Forcing every Format to declare its behavior keeps the policy in the ontology where it belongs. |
| A Kanonak-serving runtime (CLI publisher, dynamic server, CDN edge worker) MUST honor each Format's declared \`latestUrlBehavior\`. For \`serve\`: return the latest content at the latest-form URL. For \`redirect\`: return HTTP 302 (or static-host equivalent) to the pinned URL. | Servers that ignore \`latestUrlBehavior\` break the protocol's content-vs-handle contract — automated consumers can't trust that a redirect will surface the version they received. |

<!-- LookRenderer.Details: no properties -->

### Protocol Evolution

Substantive design rationale for the kanonak-protocol@2.0.0 major version. Captures the decisions worth preserving in the graph rather than trapping them in commit messages or external changelogs that no Kanonak tool can read.

**Has Recommended Rule**

| Text | Rationale |
| --- | --- |
| For idiomatic guidance about a specific vocabulary, consult the sibling \*-conventions package alongside that vocabulary (e.g. kanonak.org/transformations-conventions for the transformations vocabulary, kanonak.org/derivation-conventions for derivation authoring patterns including DRY stylesheet styling and override cascade, kanonak.org/site-conventions for the site vocabulary). The kanonak-protocol package documents only foundational protocol concerns that apply regardless of which vocabulary a document uses. | Vocabulary-specific guidance evolves at the cadence of the vocabulary itself. Bundling it with the protocol in 1.x meant kanonak-protocol had to bump every time a new transformation primitive shipped, blurring the distinction between fundamental protocol changes and vocabulary additions. 2.0.0 separated them: the protocol bumps when the protocol itself learns something new; vocabulary conventions bump independently with their respective vocabularies. |
| For datasets too large to publish as one package, partition along a stable axis into multiple packages (see package-partitioning) rather than expecting any runtime paging, filtering, or query primitive in the protocol. The protocol contract is "every package is addressable as a static file"; partitioning is the pagination. | A runtime query primitive would couple every consumer to publisher-side execution, foreclose static hosting (GitHub Pages, S3, IPFS), and introduce every server-side complexity (rate limiting, federation, indexing, search) the protocol exists to avoid. The partition-as-pagination decision was made deliberately in 2.0.0 and is preserved as a forbidden rule in package-partitioning to keep future extensions from silently re-introducing the coupling. |
| The recurring urge to add a YAML comment to a Kanonak document is a discipline signal — not a comfort to indulge. See documentation-in-the-graph for the ordered response (trust structure → existing annotation → new vocabulary as last resort). | Comments are invisible to every consumer downstream of the parser. The 1.x protocol package itself accumulated many examples whose meaning was carried in YAML comments; the 2.0.0 sweep moved that meaning into example description fields where it lives in the graph. The convention exists because authors (including the protocol's own authors) reach for comments under pressure; recognizing the urge as an ontology-gap signal redirects the energy productively. |
| Removing or renaming a public Convention, Rule, or Example from a published kanonak-protocol version is a breaking change and REQUIRES a major version bump. Earlier versions remain on disk archivally and continue to satisfy consumers pinned to them. | The 1.x → 2.0.0 transition exemplifies this. Six sections were extracted to vocabulary-conventions packages; that removal is breaking even if no programmatic consumer existed (consumers reading the human guidance lose surface area; consumers walking hasConvention via the SDK see fewer entries). Editing an existing version's content in place would have violated both the protocol's own semver convention and the standing operational rule that published packages are immutable. The protocol's authority comes from visibly holding itself to its own rules, including under self-imposed pressure to "just clean it up." |

<!-- LookRenderer.Details: no properties -->

---

*Generated from kanonak.org/kanonak-protocol@5.1.0/kanonak-protocol-spec. Edit the package, not this page.*
