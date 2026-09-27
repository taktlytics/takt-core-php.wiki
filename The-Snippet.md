# The Snippet

`SnippetRenderer` turns an [[Options|Configuration]] object into the HTML `<script>` you place in your page `<head>`. It builds a string only — no I/O, no HTTP.

```php
use Vskstudio\Takt\SnippetRenderer;
use Vskstudio\Takt\Options;

$renderer = new SnippetRenderer(new Options(domain: 'example.com'));
echo $renderer->render();
```

The emitted `data-*` attributes are driven by `Options`: `data-domain`, an optional `data-endpoint`/`data-script-origin`, a single `data-auto` token list for autocapture (`outbound`, `downloads`, `tagged`, `404`), and the advanced flags (`data-downloads-ext`, `data-exclude-localhost="false"`, `data-sample-rate`, `data-track-query`, `data-query-params`, `data-respect-dnt`, `data-enabled`).

## Modes

### `Mode::Inline` (default)

The bundle is embedded directly, so the page boots tracking with no extra request. Any `</script` sequences inside the bundle are neutralized so they cannot break out of the tag.

```php
echo (new SnippetRenderer(new Options(
    domain: 'example.com',
    outbound: true,
    files: true,
)))->render();
```

```html
<head>
  <script data-domain="example.com" data-endpoint="https://taktlytics.com/api/event" data-auto="outbound,downloads">/* bundle */</script>
</head>
```

Autocapture toggles (`outbound`, `files`, `tagged`, `notFound`) collapse into a single `data-auto` token list — here `data-auto="outbound,downloads"`.

### `Mode::Cdn`

Emits a deferred loader pointing at the jsDelivr-hosted bundle (pinned to `@0.10.0`).

```php
use Vskstudio\Takt\Mode;

echo (new SnippetRenderer(new Options(
    domain: 'example.com',
    mode: Mode::Cdn,
)))->render();
```

```html
<head>
  <script defer src="https://cdn.jsdelivr.net/npm/@vskstudio/takt-core@0.10.0/dist/takt.auto.js" data-domain="example.com" data-endpoint="https://taktlytics.com/api/event"></script>
</head>
```

### `Mode::Asset`

Emits a deferred loader pointing at a self-hosted asset at `/takt/takt.auto.js` (prefixed by `scriptOrigin` when set). Serve the bundle from that path yourself.

```php
echo (new SnippetRenderer(new Options(
    domain: 'example.com',
    mode: Mode::Asset,
)))->render();
```

```html
<head>
  <script defer src="/takt/takt.auto.js" data-domain="example.com" data-endpoint="https://taktlytics.com/api/event"></script>
</head>
```

### `Mode::Sdk`

Emits an ES module that boots the full SDK. This is the only mode that can express `scrubUrl` (a raw JS function), `exclude` (path prefixes), `redactRoutes` and `routeTemplates` (route redaction); passing any of them in another mode throws an `InvalidArgumentException`. Config is passed as a JSON literal to `init()`.

```php
echo (new SnippetRenderer(new Options(
    domain: 'example.com',
    mode: Mode::Sdk,
    exclude: ['/app', '/account'],
    scrubUrl: '(u) => u.split("?")[0]',
)))->render();
```

```html
<head>
  <script type="module">import{init}from"https://cdn.jsdelivr.net/npm/@vskstudio/takt-core@0.10.0/+esm";init(Object.assign({"domain":"example.com","endpoint":"https://taktlytics.com/api/event","exclude":["/app","/account"]},{scrubUrl:(u) => u.split("?")[0]}))</script>
</head>
```

`scrubUrl` rewrites the page URL and referrer, and since `@vskstudio/takt-core@0.9.0` also the `url` prop of autocaptured outbound link clicks (`outbound: true`) and file downloads (`files: true`). A token hidden in the path of an outbound or download link is scrubbed like the page URL. The minimal snippet of the other modes only strips the query string and hash of those links.

Route redaction options are rendered into the same `init()` call. Brace patterns are translated to the bracket syntax the browser SDK reads, and the route template of the current page becomes a constant resolver (see [[Configuration|Configuration#route-redaction]]):

```php
echo (new SnippetRenderer(new Options(
    domain: 'example.com',
    mode: Mode::Sdk,
    redactRoutes: ['/verify/{token}', '/blog/{page?}'],
)))->render();

echo (new SnippetRenderer(new Options(
    domain: 'example.com',
    mode: Mode::Sdk,
    routeTemplates: true,
    routeTemplate: '/users/{id?}',
)))->render();
```

```html
<script type="module">import{init}from"https://cdn.jsdelivr.net/npm/@vskstudio/takt-core@0.10.0/+esm";init({"domain":"example.com","endpoint":"https://taktlytics.com/api/event","redactRoutes":["/verify/[token]","/blog/[[page]]"]})</script>
<script type="module">import{init}from"https://cdn.jsdelivr.net/npm/@vskstudio/takt-core@0.10.0/+esm";init(Object.assign({"domain":"example.com","endpoint":"https://taktlytics.com/api/event","routeTemplates":true},{routeTemplate:()=>"/users/{id}"}))</script>
```

## Nonce and CSP

Pass a `nonce` in `Options` to add a `nonce` attribute, letting the snippet satisfy a strict Content-Security-Policy. This works for every mode and is especially useful with `Mode::Inline`.

```php
echo (new SnippetRenderer(new Options(
    domain: 'example.com',
    nonce: $cspNonce,
)))->render();
```

```html
<script data-domain="example.com" data-endpoint="https://taktlytics.com/api/event" nonce="r4nd0m">/* bundle */</script>
```

All attribute values are HTML-escaped.
