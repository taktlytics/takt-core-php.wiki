# Wire Payload

The [[Takt|Server-to-Server]] client POSTs each event as JSON to:

```
POST <endpoint>/api/event
Content-Type: application/json
Authorization: Bearer <apiKey>   # when an API key is set
```

When a visitor is set via `withVisitor()`, the request also carries `X-Forwarded-For` and `User-Agent` headers.

## Body

Events use compact single-character keys:

| Key | Meaning |
| --- | --- |
| `n` | event name |
| `d` | domain |
| `u` | url |
| `r` | referrer |
| `p` | props (object of string values, present only when non-empty) |
| `$` | revenue, as `{ "a": amount, "c": currency }` (present only when set) |

Example:

```json
{
  "n": "Signup",
  "d": "example.com",
  "u": "https://example.com/welcome",
  "r": "",
  "p": { "plan": "pro" },
  "$": { "a": "29.00", "c": "EUR" }
}
```

A successful ingest responds with **202 Accepted**.
