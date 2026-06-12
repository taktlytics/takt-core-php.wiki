# takt-core-php

Framework-agnostic PHP core for **Takt** analytics. It ships two things:

- a **browser snippet renderer** that emits the tracking `<script>` server-side, and
- a **server-to-server event client** for sending events directly from your backend.

Privacy-first by design: cookieless, no PII by default, and `localhost` excluded out of the box.

## Install

```bash
composer require vskstudio/takt-core-php
```

## Pages

- [[Installation]] — requirements and HTTP client setup
- [[Configuration]] — the `Options` object and `Mode` enum
- [[The Snippet|The-Snippet]] — rendering the tracking script
- [[Server to Server|Server-to-Server]] — the `Takt` ingest client
- [[Wire Payload|Wire-Payload]] — what gets sent over the wire
- [[Privacy]] — data and compliance notes

## At a glance

```php
use Vskstudio\Takt\SnippetRenderer;
use Vskstudio\Takt\Options;

echo (new SnippetRenderer(new Options(domain: 'example.com')))->render();
```

License: MIT.
