# Configuration

All snippet behavior is configured through the immutable `Options` value object.

```php
use Vskstudio\Takt\Options;
use Vskstudio\Takt\Mode;

$options = new Options(
    domain: 'example.com',
    outbound: true,
    files: true,
    tagged: true,
    notFound: true,
    fileExtensions: ['pdf', 'zip'],
    mode: Mode::Inline,
);
```

By default the tracker posts to the **hosted Takt origin** (`https://taktlytics.com/api/event`), so a bare setup works even on a static site with no backend. Pass `endpoint: '/api/event'` to restore the same-origin first-party proxy, or any absolute URL for a custom collector.

## Constructor parameters

| Name | Type | Default | Purpose |
| --- | --- | --- | --- |
| `domain` | `string` | *(required)* | The registered site domain. Emitted as `data-domain`. |
| `endpoint` | `string` | `https://taktlytics.com/api/event` | Where the browser posts events. Emitted as `data-endpoint` (omitted when it resolves to a first-party origin — see `scriptOrigin`). Pass `'/api/event'` for the same-origin proxy. |
| `scriptOrigin` | `?string` | `null` | First-party origin to serve the tracker + derive the endpoint from (`{origin}/api/event`) — dodge ad-blockers (`endpoint` wins over it). In `Mode::Asset`/`Mode::Sdk` the runtime is also served from it (`{origin}/takt/takt.auto.js`, `{origin}/takt/takt.esm.js`). Emitted as `data-script-origin`. |
| `outbound` | `bool` | `false` | When `true`, tracks outbound link clicks (the `outbound` token in `data-auto`). |
| `files` | `bool` | `false` | When `true`, tracks file download clicks (the `downloads` token in `data-auto`). |
| `fileExtensions` | `string[]` | `[]` | Restrict download tracking to these extensions, e.g. `['pdf', 'zip']` — emitted as `data-downloads-ext`. Empty keeps the tracker's default list. |
| `tagged` | `bool` | `false` | When `true`, tracks elements marked in HTML with `data-takt-event` (the `tagged` token). |
| `notFound` | `bool` | `false` | When `true`, tracks 404 pageviews (the `404` token). |
| `excludeLocalhost` | `bool` | `true` | When `false`, emits `data-exclude-localhost="false"` so localhost traffic is also tracked. |
| `nonce` | `?string` | `null` | CSP nonce. When set, adds a `nonce="…"` attribute to the `<script>`. |
| `mode` | `Mode` | `Mode::Inline` | How the runtime is delivered (see below). |

### Advanced options

Each advanced option defaults to `null` / `[]` ("unset" — the tracker's own default applies); only a non-default value is rendered.

| Name | Type | Default | Purpose |
| --- | --- | --- | --- |
| `sampleRate` | `?float` | `null` | Keep only this fraction (0–1) of hits. Emitted as `data-sample-rate`. |
| `trackQuery` | `?bool` | `null` | `true` keeps the query string + hash (`data-track-query="true"`); the default strips them. |
| `queryParams` | `string[]` | `[]` | Allowlist of query params to keep. Emitted as `data-query-params`. |
| `respectDnt` | `?bool` | `null` | `false` stops honoring Do-Not-Track / Global Privacy Control (`data-respect-dnt="false"`). |
| `enabled` | `?bool` | `null` | `false` = kill-switch, renders a no-op snippet (`data-enabled="false"`). |
| `scrubUrl` | `?string` | `null` | Raw JS URL-rewrite function. **Requires `Mode::Sdk`** (grafted verbatim into the page; keep it dev-controlled, never from user input). Throws in any other mode. Since `@vskstudio/takt-core@0.9.0` it also rewrites the `url` prop of autocaptured outbound link clicks and file downloads. |
| `exclude` | `string[]` | `[]` | Path prefixes never tracked (segment-bounded, checked at send time) — **requires `Mode::Sdk`**. Throws in any other mode rather than silently dropping the paths, since the ≤ 1 kB minimal snippet cannot express it. |
| `redactRoutes` | `string[]` | `[]` | Sensitive route patterns, sent as the pattern instead of the real path. **Requires `Mode::Sdk`**, throws in any other mode. See [Route redaction](#route-redaction). |
| `routeTemplates` | `bool` | `false` | `true` sends every page as its route template. **Requires `Mode::Sdk`**, throws in any other mode. |
| `routeTemplate` | `?string` | `null` | Route template of the page being rendered, read when `routeTemplates` is on. |

`sampleRate`, `trackQuery`, `queryParams`, `respectDnt` and `enabled` mirror to `data-*` attributes in the minimal snippet modes; `scrubUrl`, `exclude`, `redactRoutes` and `routeTemplates` live only in the full SDK, so they are expressible only in `Mode::Sdk` (`SnippetRenderer` throws otherwise).

All properties are `readonly`.

### Autocapture

Autocapture is opt-in and bundled into the vendored `takt.auto.js`. Each toggle adds a token to a single `data-auto` attribute the tracker reads:

- `outbound: true` — outbound link clicks (`outbound`)
- `files: true` — download clicks (`downloads`); narrow the matched extensions with `fileExtensions: ['pdf', 'zip']`, emitted as `data-downloads-ext`
- `tagged: true` — elements tagged in HTML with `data-takt-event` (`tagged`)
- `notFound: true` — 404 pageviews (`404`)

### Building from an array

For config files or framework bindings, `Options::fromArray()` maps a loosely-typed array onto the constructor and accepts string mode names:

```php
$options = Options::fromArray([
    'domain' => 'example.com',
    'mode' => 'cdn',          // 'inline' | 'cdn' | 'asset' | 'sdk'
    'outbound' => true,
]);
```

Keys accept both camelCase and snake_case (`scriptOrigin`/`script_origin`, `notFound`/`not_found`, `sampleRate`/`sample_rate`, `redactRoutes`/`redact_routes`, `routeTemplates`/`route_templates`, `routeTemplate`/`route_template`, …).

Unknown or missing keys fall back to the defaults above; an unrecognized `mode` falls back to `Mode::Inline`.

## The `Mode` enum

```php
namespace Vskstudio\Takt;

enum Mode
{
    case Inline;
    case Cdn;
    case Asset;
    case Sdk;
}
```

| Case | What it emits |
| --- | --- |
| `Mode::Inline` *(default)* | A `<script>` with the vendored `takt.auto.js` bundle embedded inline — no extra network request, CSP-friendly with a nonce. |
| `Mode::Cdn` | A deferred `<script defer src>` loader pointing at the jsDelivr-hosted bundle (`https://cdn.jsdelivr.net/npm/@vskstudio/takt-core@0.10.0/dist/takt.auto.js`). |
| `Mode::Asset` | A deferred `<script defer src>` loader pointing at a self-hosted `/takt/takt.auto.js` (prefixed by `scriptOrigin` when set). |
| `Mode::Sdk` | A `<script type="module">import{init}…;init({…})</script>` that boots the full SDK. The **only** mode able to express `scrubUrl` (a JS function), `exclude`, `redactRoutes` and `routeTemplates`. The module loads from `{scriptOrigin}/takt/takt.esm.js` when `scriptOrigin` is set, otherwise from jsDelivr (`@vskstudio/takt-core@0.10.0/+esm`). |

See [[The Snippet|The-Snippet]] for rendered output of each mode.

## Route redaction

Query strings are stripped by default, but path segments are sent as they are: `/verify/abc123` leaks the token. Since 0.6.0, three options replace real paths with route templates, following the rules of the browser SDK (`@vskstudio/takt-core@0.10.0`). They live only in the full SDK, so `redactRoutes` and `routeTemplates` **require `Mode::Sdk`**: in `inline`/`cdn`/`asset` mode the `SnippetRenderer` constructor throws an `InvalidArgumentException`, since the minimal snippet cannot redact.

```php
new Options(
    domain: 'example.com',
    mode: Mode::Sdk,
    redactRoutes: ['/verify/{token}', '/reset/:code', '/invoices/[id].pdf'],
);
```

`redactRoutes` lists the sensitive routes. A matching path is sent as the pattern, every other path keeps its real value. Accepted patterns:

| Syntax | Example | Meaning |
| --- | --- | --- |
| `[p]` | `/verify/[token]` | One segment |
| `[[p]]` | `/blog/[[page]]` | Optional segment |
| `[...p]` | `/docs/[...rest]` | Rest of the path |
| `(group)` | `/(app)/verify/[token]` | Ignored group |
| `:p`, `:p?` | `/reset/:code` | One segment, optional with `?` |
| `*`, `**` | `/files/**` | Segment wildcard, rest of the path |
| `{p}`, `{p?}` | `/users/{id}` | Laravel / Symfony syntax, optional with `?` |

A segment can mix text and a parameter (`[id].pdf`). The pattern that is sent is normalized: groups are dropped, and so are requirements and defaults (`{id<\d+>?1}` becomes `{id}`).

The browser SDK does not read the brace syntax, so the renderer hands it `{token}` as `[token]` and `{page?}` as `[[page]]`. A browser pageview therefore reports `/verify/[token]`, while an event sent by the [[server-to-server client|Server-to-Server]] reports `/verify/{token}`. Write bracket patterns if both must land on the same row.

```php
new Options(
    domain: 'example.com',
    mode: Mode::Sdk,
    routeTemplates: true,
    routeTemplate: '/users/{id}',
);
```

`routeTemplates: true` sends every page as its route template: `/users/42` becomes `/users/{id}`. PHP renders each page on the server, so pass the template of the current route as `routeTemplate`: it is emitted as a constant `routeTemplate: () => "/users/{id}"` resolver, in canonical form (`{id?}` becomes `{id}`). That template is not translated to brackets, so with `routeTemplates` the browser pageview and the server event both report `/users/{id}`. Without a `routeTemplate`, `redactRoutes` still applies, and the real path is sent otherwise.

`Options::withRouteTemplate(?string $routeTemplate): self` and `SnippetRenderer::withRouteTemplate(?string $routeTemplate): self` return a copy carrying a per-request template:

```php
echo $renderer->withRouteTemplate($currentRoute)->render();
```

The Laravel and Symfony bridges fill it for you. The WordPress plugin does not expose these options.

`routeTemplates` suits fully private apps. On a public site it merges every article into one row of the Pages report: prefer `redactRoutes` and list only the routes that carry a secret.

The snippet and the server client are configured separately: the `redactRoutes` of `Options` does not apply to the `Takt` client, which takes its own list (see [[Server to Server|Server-to-Server]]).
