# laravel-hexa-package-sapling

Sends a text to Sapling and returns how likely it is that AI wrote it, for the whole text and per sentence. It does not check grammar, change the text or decide what to do with the result.

## Identity

- Kind: Laravel package
- Package slug: `sapling`
- Composer name: `hexawebsystems/laravel-hexa-package-sapling`
- PHP namespace: `hexa_package_sapling`
- Version: `2.0.9`
- Installed on: Publish

## Required packages and tools

- PHP `^8.2`: the language, declared in `composer.json`.
- Laravel: routes, views and logging. Not declared in `composer.json`.
- Hexa Core `*`: credential storage, page layout, sign-in and role checks, sidebar links, package card, the record of AI requests and the protected web client. Declared in `composer.json` without a minimum version.

## Features

- **AI-text check.** `SaplingService::detect($text)` returns `success`, `message` and `data` with `score`, from 0 to 100, and `sentence_scores` as Sapling sends them. A text under 50 characters is refused and nothing is sent. Main file: `src/Services/SaplingService.php`.
- **Key test.** `SaplingService::testApiKey($apiKey = null)` sends one short sentence and reports whether the key works. Without an argument it tests the saved key. No page of this package calls it.
- **Usage record.** Every request is recorded through Hexa Core with its characters, words and outcome.

## How it is used

Every route needs a signed-in user whose role allows that route name (`web`, `auth`, `locked`, `system_lock`, `two_factor`, `role`).

| Route | Name | What it does |
| --- | --- | --- |
| `GET /raw-sapling` | `sapling.index` | Test page for a text; shows the last four characters of the saved key |
| `POST /sapling/detect` | `sapling.detect` | Checks `text`, at least 50 characters |

The package has no commands.

## Settings

- The Sapling key: Hexa Core credential `sapling` / `api_key`, no default. The package only reads it and has no page to save it; the host application saves it.
- `sapling.version` in `config/sapling.php`: the package version.

## Extension points

- The package offers no events, no contracts and no settings for a host to change.

## What it calls

- Hexa Core: `CredentialService`, `SafeOutboundHttpClient`, `AiTransactionRecorder` and `PackageRegistryService`.
- Sapling, at `api.sapling.ai`: its AI check, version 1. No redirects, at most 4 MB and 30 seconds (10 for the key test).

## Code layout

- `src/Services/`: the connection to Sapling.
- `src/Http/Controllers/`: the pages and their actions.
- `src/Providers/`: the service provider.
- `config/` and `routes/`: defaults and routes.
- `resources/views/`: the test page.
- `tests/`: the tests.

## Tests

Covered: the request and its limits, the score and sentence fields, failures without showing the key, the key test, and that the package starts with every route behind sign-in.

Run from the application root: `php scripts/test-packages.php --package=laravel-hexa-package-sapling`
