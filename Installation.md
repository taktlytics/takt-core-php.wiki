# Installation

```bash
composer require vskstudio/takt-core-php
```

## Requirements

- **PHP 8.1+**
- A **PSR-18** HTTP client
- **PSR-17** request and stream factories

The package depends on `psr/http-client`, `psr/http-factory` and `php-http/discovery`. It does not ship a concrete HTTP client, so you must have one installed in your project. The [`Takt`](Server-to-Server) client auto-discovers an installed PSR-18 client and PSR-17 factories via `php-http/discovery`.

A common pairing:

```bash
composer require nyholm/psr7 symfony/http-client
```

`nyholm/psr7` provides the PSR-17 factories; `symfony/http-client` provides the PSR-18 client. Any compliant alternatives work, and you can also inject your own instances into the `Takt` constructor instead of relying on discovery.

> The discovery plugin is enabled in `composer.json` via `allow-plugins`. If your project disables Composer plugins globally, allow `php-http/discovery` so auto-discovery works.

The [[SnippetRenderer|The-Snippet]] has **no** HTTP requirement — it only builds an HTML string.
