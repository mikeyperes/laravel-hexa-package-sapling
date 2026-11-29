# laravel-hexa-package-sapling

Submit text to Sapling for AI detection and return overall and sentence-level results.

## Identity

- Kind · Laravel package
- Package slug · `sapling`
- Composer · `hexawebsystems/laravel-hexa-package-sapling`
- PHP namespace · `hexa_package_sapling`
- Version · `2.0.8`
- Requires PHP · `^8.2`
- Installed on · Publish

## Features

- Use the raw page to enter text. `src/Services/SaplingService.php` calls the provider, normalizes the result, and records detection usage. The service also exposes an API key probe.

## How it is used

These routes use the application’s authenticated web and role middleware.

| Route | Name |
| --- | --- |
| `GET /raw-sapling` | `sapling.index` |
| `POST /sapling/detect` | `sapling.detect` |

## Settings

- Supply `sapling` / `api_key` through the Hexa Core credential vault.

## What it calls

Sapling AI detection API and Hexa Core credential storage, AI transaction recording, and outbound HTTP client.

## Code layout

- `src/` contains the provider and package implementation.
- `routes/` registers the package’s web routes.
- `config/` holds package defaults.
- `resources/` contains the package views and any browser assets.

## Tests

Coverage lives in `tests/Feature/SaplingServiceTest.php`.

From the Publish application root, run `vendor/bin/phpunit packages/hexawebsystems/laravel-hexa-package-sapling/tests`.
