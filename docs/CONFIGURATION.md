# Configuration

All options live under the `nowo_wallet_qr` root key.

## Table of contents

- [Google Wallet (Android)](#google-wallet-android)
- [Apple Wallet (iOS)](#apple-wallet-ios)
- [QR code rendering](#qr-code-rendering)
- [Allowlist scope](#allowlist-scope)
- [Runtime settings (REQ-RUNTIME-004)](#runtime-settings-req-runtime-004)
- [Environment variables](#environment-variables)

## Google Wallet (Android)

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `google_wallet.enabled` | bool | `false` | Enable JWT save-link generation |
| `google_wallet.issuer_id` | string | `''` | Google Wallet issuer ID |
| `google_wallet.service_account_json` | string | `''` | Absolute path to service account JSON |
| `google_wallet.origins` | string[] | `[]` | Optional JWT `origins` claim |

With `enabled: true`, both `issuer_id` and `service_account_json` must be non-empty, otherwise the container fails to compile with `InvalidConfigurationException` (it used to disable the integration silently).

The save link builder also receives two optional services (no configuration key): the PSR-20 clock (`Psr\Clock\ClockInterface`, FrameworkBundle's `clock` service) for the JWT `iat` claim, and the PSR-3 `logger` on the `wallet_qr` Monolog channel. When either is missing, the builder falls back to the system clock / a null logger. See [SECURITY.md](SECURITY.md#logging) for what is logged.

Example:

```yaml
nowo_wallet_qr:
    google_wallet:
        enabled: true
        issuer_id: '%env(GOOGLE_WALLET_ISSUER_ID)%'
        service_account_json: '%kernel.project_dir%/config/google-wallet-service-account.json'
        origins:
            - www.example.com
```

## Apple Wallet (iOS)

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `apple_wallet.enabled` | bool | `false` | Enable pass download URL builder |
| `apple_wallet.pass_download_url_pattern` | string | `''` | URL with `{pass_id}` placeholder |

With `enabled: true`, an empty pattern or one without `{pass_id}` fails container compilation with `InvalidConfigurationException` (it used to disable the integration silently). A pattern from `%env()%` is only checked at runtime, when the first link is built (`WalletConfigurationException`).

Example:

```yaml
nowo_wallet_qr:
    apple_wallet:
        enabled: true
        pass_download_url_pattern: 'https://www.example.com/wallet/{pass_id}.pkpass'
```

Your application must serve the `.pkpass` file at the resolved URL with the correct `application/vnd.apple.pkpass` content type.

## QR code rendering

QR PNG rendering lives in the **required** dependency [QrCodeBundle](https://github.com/nowo-tech/QrCodeBundle). Preferred config root: **`nowo_qr_code`**.

Legacy keys under `nowo_wallet_qr.qr_code` are still supported and forwarded to `nowo_qr_code`, but the node is **deprecated** since 3.2: setting it triggers a Symfony config deprecation (`The "nowo_wallet_qr.qr_code" option is deprecated ...`). Move the values to `nowo_qr_code`. `qr_code.error_correction` is validated as an enum: any other value fails container compilation with a message naming the path and the allowed values.

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `qr_code.size` | int | `300` | Image size in pixels (64–1024) |
| `qr_code.margin` | int | `10` | Quiet zone margin |
| `qr_code.error_correction` | string | `high` | `low`, `medium`, `quartile`, or `high` |
| `qr_code.url_allowlist` | string[] | `[]` | Optional host/URL patterns for `createQrForUrl` / `wallet_qr_for_url` **only** (see [Allowlist scope](#allowlist-scope)). Empty = any `http`/`https` URL. In production, set real hosts: QrCodeBundle `^1.4.6` fails compile when `url_allowlist_required` is true and the list is empty or only `example.com`. |

Preferred:

```yaml
nowo_qr_code:
    default_profile: default
    profiles:
        default:
            size: 300
            margin: 10
            error_correction: high
            url_allowlist:
                - example.com
```

Flat keys (`size`, `margin`, …) are also accepted and normalized into `profiles.default` by QrCodeBundle.

Example with URL allowlist (legacy key, deprecated since 3.2 — triggers a config deprecation):

```yaml
nowo_wallet_qr:
    qr_code:
        size: 300
        url_allowlist:
            - example.com
            - 'url#^https://cdn\.example\.com/#'
```

## Allowlist scope

`url_allowlist` (`nowo_qr_code.profiles.*.url_allowlist`, or legacy `nowo_wallet_qr.qr_code.url_allowlist`) is enforced **only** for arbitrary URLs: `WalletQrService::createQrForUrl()` and the Twig `wallet_qr_for_url()`.

Links built by the bundle from trusted configuration are encoded **without** the allowlist check:

- `createGoogleWalletQr()` → always `https://pay.google.com/gp/v/save/<signed JWT>`;
- `createAppleWalletQr()` → your `apple_wallet.pass_download_url_pattern` with the URL-encoded pass id.

So `pay.google.com` / your pass host do **not** need to be in the allowlist for those methods (listing them is harmless). Do not pass user-supplied URLs to `createQrForUrl()` / `wallet_qr_for_url()` without an allowlist.

## Runtime settings (REQ-RUNTIME-004)

**None of the bundle's settings is DB-capable: every key is env-only (read when the container is built, never from the
database), so the bundle has no settings port, no Instance Settings section and no `runtime_settings.source`.** A bundle
with no DB-capable setting takes the documentation-only path of REQ-RUNTIME-004 (rule 6 classification).

| Key | Type | Default | Secret | Env-only | Class and why |
| --- | --- | --- | --- | --- | --- |
| `google_wallet.enabled` | bool | `false` | no | yes | compile-time wiring: whether the Google save-link builder service exists (and it fails the build when the issuer or key is missing) |
| `google_wallet.issuer_id` | string | `''` | no | yes | outbound API setting: Google Wallet issuer id put in every signed JWT |
| `google_wallet.service_account_json` | string (path) | `''` | no (a path to the secret key) | yes | security control: the signing key location; needed before the database and never stored there |
| `google_wallet.origins` | string[] | `[]` | no | yes | security control: the JWT `origins` claim restricts where a save may start |
| `apple_wallet.enabled` | bool | `false` | no | yes | compile-time wiring: whether the pass download URL builder exists |
| `apple_wallet.pass_download_url_pattern` | string | `''` | no | yes | outbound URL: the host of the encoded link; a database value would let an editor point passes at another host |
| `qr_code.size` | int | `300` | no | yes (here) | deprecated since 3.2 and compile-time only: forwarded to `nowo_qr_code`, this bundle never reads it. The display default is DB-capable in QrCodeBundle |
| `qr_code.margin` | int | `10` | no | yes (here) | same as `qr_code.size` |
| `qr_code.error_correction` | enum | `high` | no | yes (here) | same as `qr_code.size` |
| `qr_code.url_allowlist` | string[] | `[]` | no | yes | security control: the URL allowlist (QrCodeBundle owns it, with an env ceiling for database profiles since 1.16) |

**Where the QR display values (size, margin, error correction) can come from the database.** WalletQrBundle renders
nothing itself: `QrCodeService` of the required `nowo-tech/qr-code-bundle` does, with its own profiles and its own
runtime-settings classification ([QrCodeBundle CONFIGURATION](https://github.com/nowo-tech/QrCodeBundle/blob/main/docs/CONFIGURATION.md#runtime-settings-req-runtime-004)).
Configure `nowo_qr_code` (preferred, and the only place a database profile can change them) instead of the deprecated
`nowo_wallet_qr.qr_code`. The bundle owns no secret it could keep in the database and makes no outbound request other
than the Google save link, which it only builds (no HTTP call).

## Environment variables

Recommended secrets handling:

```dotenv
GOOGLE_WALLET_ISSUER_ID=3388000000000000000
```

Store the service account JSON outside the web root and reference it via `service_account_json`.
