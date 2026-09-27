# Server to Server

The `Takt` client sends events to the ingest API directly from your backend — useful for events that never touch the browser (webhooks, background jobs, server-side conversions), while still attributing them to the real visitor.

```php
use Vskstudio\Takt\Takt;
use Vskstudio\Takt\Revenue;

$takt = new Takt($endpoint, 'example.com', $apiKey);

$takt
    ->withVisitor($request->ip(), $request->userAgent())
    ->event('Signup', ['plan' => 'pro'], new Revenue('29.00', 'EUR'));

// or a pageview
$takt->withVisitor($ip, $userAgent)->pageview('https://example.com/welcome');
```

## Constructor

```php
public function __construct(
    string $endpoint,
    string $domain,
    ?string $apiKey = null,
    ?ClientInterface $httpClient = null,
    ?RequestFactoryInterface $requestFactory = null,
    ?StreamFactoryInterface $streamFactory = null,
    array $redactRoutes = [],
)
```

- **`$endpoint`** — base URL of your Takt instance. Events are POSTed to `<endpoint>/api/event`.
- **`$domain`** — the registered site domain the events belong to.
- **`$apiKey`** — ingest API key. When set, it is sent as `Authorization: Bearer <key>`.
- The HTTP client and factories are optional; when omitted they are auto-discovered via `php-http/discovery` (see [[Installation]]). Inject your own to override.
- **`$redactRoutes`**: sensitive route patterns applied to every call. See [Route redaction](#route-redaction).

### API key

The ingest API key is **domain-bound**: it is scoped to a single site and is only valid for events whose `domain` matches. A successful ingest returns HTTP **202 Accepted** — the event has been accepted for processing.

## Methods

### `withVisitor(?string $ip, ?string $userAgent): self`

Returns a clone configured to forward the visitor's IP (`X-Forwarded-For`) and user agent (`User-Agent`) so events are attributed to the visitor instead of your server. Always set this when you know the originating visitor.

### `event(string $name, array $props = [], ?Revenue $revenue = null, ?string $url = null, ?string $referrer = null, ?string $route = null): void`

Sends a custom event. `$props` is an array of scalar values (cast to strings on the wire). `$revenue` attaches a monetary value. `$url` is the page URL the event is associated with. `$referrer` is the referring URL; omit it (the wire `r` key defaults to an empty string) when there is no meaningful referrer for a server-side event. `$route` sends this call under a route template (see [Route redaction](#route-redaction)).

### `pageview(?string $url = null, ?string $referrer = null, ?string $route = null): void`

Convenience wrapper that sends an event named `pageview` for `$url`, with an optional `$referrer` and `$route`.

### `withRoute(string|\Closure|null $route): self`

Returns a clone whose calls are all sent under a default route template. It takes a string, or a closure resolved at send time; a closure that throws or does not return a string is ignored. An explicit `$route` argument wins over it.

### `strict(): self`

By default the client is **fire-and-forget**: transport errors and non-202 responses are swallowed. `strict()` returns a clone that throws a `RuntimeException` on transport failure or any status other than 202 — handy in tests.

## Route redaction

The client redacts routes with the same patterns as the snippet (`[p]`, `[[p]]`, `[...p]`, `(group)`, `:p`, `:p?`, `*`, `**`, `{p}`, `{p?}`, see [[Configuration|Configuration#route-redaction]]), configured on the client itself:

```php
$takt = new Takt(Options::HOSTED_ORIGIN, 'example.com', $apiKey, redactRoutes: ['/verify/{token}']);

$takt->pageview('https://example.com/verify/abc123');

$takt->event('Verified', url: 'https://example.com/users/42', route: '/users/{id}');

$perRequest = $takt->withRoute(fn (): ?string => $router->currentTemplate());
```

- `redactRoutes` applies to the page URL and the same-origin referrer of every call: `/verify/abc123` is sent as `/verify/{token}`.
- `route` sends one call under a route template: the URL above is sent as `https://example.com/users/{id}`.
- `withRoute()` sets a default template for every call of the returned client.
- Braces are not translated on the server, so a server event reports `/verify/{token}` where a browser pageview reports `/verify/[token]`. Use bracket patterns if both must land on the same row.
- With a template (`route` or `withRoute()`), a same-origin referrer is reduced to the site origin, since its template is unknown.

## Revenue

```php
use Vskstudio\Takt\Revenue;

$revenue = new Revenue('29.00', 'EUR');
```

`Revenue` carries an `amount` (string) and a `currency`. The currency must be a **3-letter uppercase** code (e.g. `EUR`, `USD`); anything else throws `InvalidArgumentException`. Keeping the amount as a string avoids float rounding issues.

See [[Wire Payload|Wire-Payload]] for the exact request shape.
