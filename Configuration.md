# Configuration

All snippet behavior is configured through the immutable `Options` value object.

```php
use Vskstudio\Takt\Options;
use Vskstudio\Takt\Mode;

$options = new Options(
    domain: 'example.com',
    endpoint: '/api/event',
    outbound: false,
    files: false,
    excludeLocalhost: true,
    nonce: null,
    mode: Mode::Inline,
);
```

## Constructor parameters

| Name | Type | Default | Purpose |
| --- | --- | --- | --- |
| `domain` | `string` | *(required)* | The registered site domain. Emitted as `data-domain`. |
| `endpoint` | `string` | `'/api/event'` | Path/URL the browser posts events to. Emitted as `data-endpoint`. |
| `outbound` | `bool` | `false` | When `true`, tracks outbound link clicks (`data-outbound`). |
| `files` | `bool` | `false` | When `true`, tracks file download clicks (`data-files`). |
| `excludeLocalhost` | `bool` | `true` | When `false`, emits `data-exclude-localhost="false"` so localhost traffic is also tracked. |
| `nonce` | `?string` | `null` | CSP nonce. When set, adds a `nonce="…"` attribute to the `<script>`. |
| `mode` | `Mode` | `Mode::Inline` | How the bundle is delivered (see below). |

All properties are `readonly`.

### Building from an array

For config files or framework bindings, `Options::fromArray()` maps a loosely-typed array onto the constructor and accepts string mode names:

```php
$options = Options::fromArray([
    'domain' => 'example.com',
    'mode' => 'cdn',          // 'inline' | 'cdn' | 'asset'
    'outbound' => true,
]);
```

Unknown or missing keys fall back to the defaults above; an unrecognized `mode` falls back to `Mode::Inline`.

## The `Mode` enum

```php
namespace Vskstudio\Takt;

enum Mode
{
    case Inline;
    case Cdn;
    case Asset;
}
```

| Case | What it emits |
| --- | --- |
| `Mode::Inline` *(default)* | A `<script>` with the bundle embedded inline — no extra network request. |
| `Mode::Cdn` | A deferred `<script defer src>` loader pointing at the jsDelivr-hosted bundle (`@vskstudio/takt-core`). |
| `Mode::Asset` | A deferred `<script defer src>` loader pointing at a self-hosted `/takt/takt.js`. |

See [[The Snippet|The-Snippet]] for rendered output of each mode.
