# Upgrading

## Table of contents

- [Unreleased](#unreleased)
- [To 3.4.1](#to-341)
- [To 3.4.0](#to-340)
- [To 3.3.0](#to-330)
- [To 3.2.0](#to-320)
- [To 3.1.0](#to-310)
- [To 3.0.12](#to-3012)
- [To 3.0.11](#to-3011)
- [To 3.0.10](#to-3010)
- [From 3.0.8 to 3.0.9](#from-308-to-309)
- [From 3.0.7 to 3.0.8](#from-307-to-308)
- [From 3.0.6 to 3.0.7](#from-306-to-307)
- [3.x](#3x)
  - [3.0.6](#306)
  - [3.0.5](#305)
  - [3.0.4](#304)
  - [3.0.3](#303)
  - [3.0.2](#302)
  - [3.0.1](#301)
  - [3.0.0](#300)
- [2.x](#2x)
  - [2.1.5](#215)
  - [2.1.4](#214)
  - [2.1.3](#213)
  - [2.1.2](#212)
  - [2.1.1](#211)
  - [2.1.0](#210)
  - [2.0.0](#200)
- [1.x](#1x)
  - [1.1.0](#110)
  - [1.0.0](#100)

## Unreleased

Nothing to do: documentation only (REQ-RUNTIME-004, every setting is env-only). To change the QR size, margin or error
correction without a deploy, configure `nowo_qr_code` and use QrCodeBundle's database profiles instead of the deprecated
`nowo_wallet_qr.qr_code`.

## To 3.4.1

From **3.4.0**:

```bash
composer update nowo-tech/wallet-qr-bundle
```

## To 3.4.0

From **3.3.0**: no action. The three interfaces are new and additive; the class service ids still work. Type-hint `WalletQrServiceInterface` in your own code to be able to swap or double it. To sign Google Wallet links or build Apple pass URLs your own way, implement `GoogleWalletSaveLinkBuilderInterface` / `AppleWalletPassLinkBuilderInterface` (see [ARCHITECTURE](ARCHITECTURE.md)).

## To 3.3.0

From **3.2.0**:

```bash
composer update nowo-tech/wallet-qr-bundle
```

- **Requires `nowo-tech/qr-code-bundle` ^1.11, which changes what allowlist patterns mean.** A `#…#` pattern is now
  matched against the **host only**, so an existing host pattern can only become stricter, never wider.
- **Full-URL regexes must use the explicit `url#^…#` form**, for example `url#^https://cdn\.example\.com/#`. An old
  full-URL regex such as `#^https://cdn\.example\.com/#` now **fails container compilation** with a clear message.
  Update the configuration before deploying.
- Keep each `url#^…#` pattern a single anchored alternative. Do not use `|` at the top level: an unanchored
  alternative matches anywhere in the URL.

## To 3.2.0

From **3.1.0**:

```bash
composer update nowo-tech/wallet-qr-bundle
```

```bash
composer update nowo-tech/wallet-qr-bundle
```

- **New runtime dependencies:** `symfony/clock`, `psr/clock` and `psr/log` (all already present in most Symfony apps). No configuration change.
- **Deprecated `nowo_wallet_qr.qr_code`:** setting it now triggers a Symfony config deprecation. Move `size`, `margin`, `error_correction` and `url_allowlist` to `nowo_qr_code` (`profiles.default.*` or the flat keys) and delete the `qr_code:` block from `config/packages/nowo_wallet_qr.yaml`. The values are still forwarded until the node is removed in the next major.
- **Stricter `qr_code.error_correction`:** only `low`, `medium`, `quartile` or `high` are accepted; any other value now fails container compilation (it used to be passed through to QrCodeBundle).
- **Logging:** Google Wallet signing logs start (`debug`), success (`info`) and failures (`error`) on the `wallet_qr` Monolog channel, without secrets. Route or silence the channel in your Monolog config if needed.

## To 3.1.0

From **3.0.12** — fail fast on incomplete wallet config, clearer Twig errors, Symfony >=7.4.

```bash
composer update nowo-tech/wallet-qr-bundle
```

- **Symfony 7.4+** is now required (was 7.0+); 8.x unchanged.
- **Fail-fast wallet config:** if you set `google_wallet.enabled: true` (or `apple_wallet.enabled: true`) without complete settings, the container now fails to compile. Either complete `issuer_id` + `service_account_json` (or a `pass_download_url_pattern` containing `{pass_id}`), or set `enabled: false` — e.g. per environment with `when@dev`.

## To 3.0.12

From **3.0.11** — dependency refresh and repository maintenance.

```bash
composer update nowo-tech/wallet-qr-bundle
```

- No breaking changes. No application upgrade steps.

## To 3.0.11

From **3.0.10** — dependency refresh only.

```bash
composer update nowo-tech/wallet-qr-bundle
```

- No breaking changes. No application upgrade steps.

## To 3.0.10

From **3.0.9** — REQ-CS-008 Igor FrankenPHP worker audit (igor-php require-dev, igor.json, make igor).

```bash
composer update nowo-tech/wallet-qr-bundle
php bin/console cache:clear
```

- No application upgrade steps for require-dev Igor tooling (REQ-CS-008). Consumers do not pull `igor-php/igor-php` transitively.

This document describes how to upgrade between versions of Wallet QR Bundle.

## From 3.0.8 to 3.0.9

No breaking changes for Wallet QR APIs. Raises the required [`nowo-tech/qr-code-bundle`](https://github.com/nowo-tech/QrCodeBundle) to **`^1.4.9`** so FrankenPHP **worker** mode with the kernel **not** reset between requests (`reset_kernel` / equivalent off) stays correct when QR profiles use the database (`use_database_config: true`). See [FRANKENPHP-WORKER-AUDIT.md](FRANKENPHP-WORKER-AUDIT.md).

```bash
composer update nowo-tech/wallet-qr-bundle nowo-tech/qr-code-bundle
```

## From 3.0.7 to 3.0.8

No breaking changes. **No application upgrade steps.** Updates the required `nowo-tech/qr-code-bundle` to **1.4.8**.

```bash
composer update nowo-tech/wallet-qr-bundle nowo-tech/qr-code-bundle
```

## From 3.0.6 to 3.0.7

No breaking changes. **No application upgrade steps.**

```bash
composer update nowo-tech/wallet-qr-bundle
```

## 3.x

### 3.0.6

From **3.0.5** — **Replace the Flex `example.com` allowlist before production.** The recipe no longer ships that placeholder. Wallet QR URL encoding is enforced by [`nowo-tech/qr-code-bundle`](https://github.com/nowo-tech/QrCodeBundle) **`^1.4.6`**: with `url_allowlist_required: true`, compile fails if the allowlist is empty or only `example.com`.

1. Update both packages:

```bash
composer update nowo-tech/wallet-qr-bundle nowo-tech/qr-code-bundle
```

2. Set production hosts (prefer `nowo_qr_code`; legacy `nowo_wallet_qr.qr_code.url_allowlist` is still prepended):

```yaml
# config/packages/prod/nowo_qr_code.yaml
nowo_qr_code:
    url_allowlist_required: true
    profiles:
        default:
            url_allowlist:
                - pay.google.com
                - wallet.apple.com
```

3. Apps that still have `url_allowlist: [example.com]` from an older recipe **will fail compile** after QrCodeBundle 1.4.6 until that list is replaced. That is intentional.

```bash
php bin/console cache:clear --env=prod
```

### 3.0.5

No application upgrade steps.

```bash
composer update nowo-tech/wallet-qr-bundle
```

### 3.0.4

From **3.0.3** — No application upgrade steps. Documentation-only release.

```bash
composer update nowo-tech/wallet-qr-bundle
```

### 3.0.3

From **3.0.2** — Review production SSRF config. Flex recipe `when@prod` ships a `qr.url_allowlist` placeholder. Replace with allowed host patterns before generating wallet QR codes from user URLs.

```bash
composer update nowo-tech/wallet-qr-bundle
php bin/console cache:clear
```

### 3.0.2

- **No action required.** Demos only: Hot Reload Bundle `^1.4`; Symfony 8 is the only shipped demo (Symfony 6/7 demo apps removed).

```bash
composer update nowo-tech/wallet-qr-bundle
```

### 3.0.1

- **No action required.** Adds a unit test for the legacy `nowo_wallet_qr.qr_code` → `nowo_qr_code` prepend bridge when configs omit or misuse `qr_code`. Behaviour unchanged from **3.0.0**.

```bash
composer update nowo-tech/wallet-qr-bundle
```

### 3.0.0

**Breaking:** QR generation moved to the required dependency [`nowo-tech/qr-code-bundle`](https://github.com/nowo-tech/QrCodeBundle).

1. Update the package (QrCodeBundle is installed automatically):

```bash
composer update nowo-tech/wallet-qr-bundle
```

2. Enable **both** bundles (Flex recipe registers them; otherwise add manually):

```php
// config/bundles.php
Nowo\QrCodeBundle\NowoQrCodeBundle::class => ['all' => true],
Nowo\WalletQrBundle\NowoWalletQrBundle::class => ['all' => true],
```

3. Prefer QR options under `nowo_qr_code`. Existing `nowo_wallet_qr.qr_code` keys still work (prepended onto `nowo_qr_code`).

```yaml
# config/packages/nowo_qr_code.yaml
nowo_qr_code:
    size: 300
    margin: 10
    error_correction: high
    url_allowlist: []
```

4. If you construct services manually, inject `Nowo\QrCodeBundle\Service\QrCodeService` (built with `ProfileResolver`). Deprecated WalletQr aliases remain for `QrCodeDataUriRenderer`, `QrUrlPolicy`, and `InvalidWalletQrUrlException`.

5. For QR codes without wallet links, use `QrCodeService` / Twig `qr_code_data_uri` / `qr_code_for_url` / `<twig:NowoQrCode>` from QrCodeBundle.

## 2.x

### 2.1.5

- **No action required** for typical applications using DI defaults. Flat container parameters `nowo_wallet_qr.config.qr_code.*` are now registered so Symfony can resolve `%nowo_wallet_qr.config.qr_code.size%` (and related keys) from `services.yaml`.
- **CI / tests:** PHPUnit and GitHub Actions set `SYMFONY_DEPRECATIONS_HELPER=max[direct]=0` (REQ-SF-005). Applications should treat new direct Symfony deprecations as regressions when upgrading.
- **Demos:** Symfony 8 demos use FrankenPHP **PHP 8.5** images (`dunglas/frankenphp:1-php8.5-alpine`); images install PHP **gd** for QR PNG rendering.

```bash
composer update nowo-tech/wallet-qr-bundle
```

### 2.1.4

- **No action required** for applications using the Packagist package. Demo-only: FrankenPHP mode is controlled with `FRANKENPHP_MODE` (`classic` or `worker`). See [DEMO-FRANKENPHP.md](DEMO-FRANKENPHP.md) if you run or copy the bundled demos.

### 2.1.3

- **No action required** for application code. Maintenance release: git hygiene (REQ-GIT-001), Code of Conduct, CI docs, and lock sync; no API or runtime changes.
- **Contributors:** run `make setup-hooks` so `commit-msg` strips accidental Cursor co-author trailers. See [GITHUB_CI.md](GITHUB_CI.md).

### 2.1.2

- **No action required.** Maintenance release: dev lock sync and `.gitignore` only; no API or runtime changes.

### 2.1.1

- **No action required.** Test-only patch; runtime behaviour unchanged since 2.1.0.

### 2.1.0

- **URL validation:** `createQrForUrl` and `wallet_qr_for_url` now reject non-http(s) schemes (`javascript:`, `data:`, etc.) with `InvalidWalletQrUrlException`. If you passed only valid https URLs, no change is required.
- **Optional allowlist:** set `qr_code.url_allowlist` to restrict which hosts/URLs can be encoded (see [Configuration](CONFIGURATION.md)).
- **Manual instantiation:** if you construct `WalletQrService` yourself (outside DI), pass `QrUrlPolicy` as the second constructor argument.
- **Demos:** `demo/symfony8` removed; use `demo/symfony8`, or `demo/symfony8-php85`.

### 2.0.0

- **Breaking:** PHP **8.2+** and Symfony **^7.0 || ^8.0** are now required.
- Upgrade your application to PHP 8.2+ and Symfony 7 or 8 before updating the bundle.
- Stay on **1.1.x** if you still run PHP 8.1 or Symfony 6.

## 1.x

### 1.1.0

- **No breaking changes** for applications consuming the bundle from Packagist. The public API in `WalletQrService`, Twig helpers, and configuration keys is unchanged.
- **CI / demos**: Symfony 7 demo now targets **7.4**; Symfony 8 demos target **8.1**. This does not affect runtime requirements of the bundle itself (`^6.0 || ^7.0 || ^8.0`).
- **Documentation**: GitHub links now point to `nowo-tech/WalletQrBundle`. No action required unless you copied old URLs into your project docs.
- **Contributors**: optional pre-commit hooks via `make setup-hooks` (runs `cs-check` and `test` before each commit).

### 1.0.0

First stable release.

- **Requirements:** PHP >= 8.1, Symfony ^6.0 || ^7.0 || ^8.0.
- Google Wallet save links (JWT), Apple Wallet pass URL builder, QR data URI rendering, and Twig helpers.
