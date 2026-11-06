*Class*

# Latest URL Behavior

How a server should respond when an unversioned (latest-form) URL of this format is requested. Two canonical instances: \`serve\` (return latest content directly) and \`redirect\` (302 to the pinned URL). Format instances declare their behavior via the \`latestUrlBehavior\` property.

[Class](core-rdf.~Class)

<!-- LookRenderer.Details: no properties -->

## Instances (2)

- [Redirect](formats.redirect) — Return an HTTP 302 redirect to the pinned (exact-version) URL. The latest-form URL is a redirect, never a content URL. Appropriate for machine-facing formats…
- [Serve](formats.serve) — Return the latest content at the latest URL directly. The URL the user sees and bookmarks is the latest-form. Appropriate for human-facing formats (HTML, SVG,…

## Referenced by

### ← Range

- [Latest URL Behavior](formats.latestUrlBehavior) — How a server should respond to a latest-form URL of this format. \`serve\` for human-facing formats — return latest content at the latest URL, so users can…

---

*Generated from kanonak.org/formats@1.4.0/LatestUrlBehavior. Edit the package, not this page.*
