# The Snippet

`SnippetRenderer` turns an [[Options|Configuration]] object into the HTML `<script>` you place in your page `<head>`. It builds a string only — no I/O, no HTTP.

```php
use Vskstudio\Takt\SnippetRenderer;
use Vskstudio\Takt\Options;

$renderer = new SnippetRenderer(new Options(domain: 'example.com'));
echo $renderer->render();
```

The emitted `data-*` attributes are driven by `Options`: `data-domain`, `data-endpoint`, and the optional flags `data-outbound`, `data-files` and `data-exclude-localhost="false"`.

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
  <script data-domain="example.com" data-endpoint="/api/event" data-outbound data-files>/* bundle */</script>
</head>
```

### `Mode::Cdn`

Emits a deferred loader pointing at the jsDelivr-hosted bundle.

```php
use Vskstudio\Takt\Mode;

echo (new SnippetRenderer(new Options(
    domain: 'example.com',
    mode: Mode::Cdn,
)))->render();
```

```html
<head>
  <script defer src="https://cdn.jsdelivr.net/npm/@vskstudio/takt-core/dist/takt.js" data-domain="example.com" data-endpoint="/api/event"></script>
</head>
```

### `Mode::Asset`

Emits a deferred loader pointing at a self-hosted asset at `/takt/takt.js`. Serve the bundle from that path yourself.

```php
echo (new SnippetRenderer(new Options(
    domain: 'example.com',
    mode: Mode::Asset,
)))->render();
```

```html
<head>
  <script defer src="/takt/takt.js" data-domain="example.com" data-endpoint="/api/event"></script>
</head>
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
<script data-domain="example.com" data-endpoint="/api/event" nonce="r4nd0m">/* bundle */</script>
```

All attribute values are HTML-escaped.
