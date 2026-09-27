# Privacy

Takt is built to measure traffic without surveilling people.

- **Cookieless.** The snippet sets no cookies and uses no persistent client-side identifiers.
- **No PII by default.** Only the fields you explicitly send are transmitted — event name, domain, URL, referrer, and any props you pass. Props are your choice; don't put personal data in them.
- **Localhost excluded by default.** `excludeLocalhost` defaults to `true`, so local development traffic is not counted. Opt in explicitly by setting it to `false`.
- **Respectful defaults.** The browser snippet honors Do-Not-Track and Global Privacy Control, and is designed for SPA navigation without extra tracking surface. Only pass `respectDnt: false` if you know exactly why. `exclude` (a `Mode::Sdk`-only option) lets you list path prefixes that are never tracked (e.g. `/app`, `/account`).
- **Route redaction.** Paths are sent as they are, so a route carrying a secret (`/verify/abc123`) leaks it. `redactRoutes` sends the listed routes as their pattern, and `routeTemplates` sends every page as its route template, both in `Mode::Sdk` only; the server client takes `redactRoutes` and a per-call `route`. See [[Configuration|Configuration#route-redaction]] and [[Server to Server|Server-to-Server]].
- **Minimal wire format.** Events carry compact keys and no client-side fingerprint; see [[Wire Payload|Wire-Payload]].

Because there are no cookies and no personal identifiers by default, Takt fits a **GDPR-friendly**, consent-light analytics setup. As always, review your own data flows — particularly any custom props or server-side attribution via [[withVisitor|Server-to-Server]] — against the regulations that apply to you.
