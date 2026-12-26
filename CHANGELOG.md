# Changelog

## Unreleased

## 0.1.1 - 2026-12-26

Tested with Blood 0.0.23.

### Changed

- Updated the workspace and its locked dependencies to Blood 0.0.23.
- Switched OAuth field encoding and callback page escaping to Blood's `std.url` and `html` helpers.

### Fixed

- Device polling now advances the supplied test clock on the first wait, preventing an extra token request near expiry after a timeout or `slow_down`.
- Authorization URLs keep `response_type` separate when the last provider query value ends in a literal `?`.

## 0.1.0 - 2026-12-25

Tested with Blood 0.0.22.

### Added

- `Secret`, `Provider`, `Redirect`, `Token`, `AccountInfo`, `StoreAction`, and `Error` with constant-time secret comparison and `<secret>` redaction in `Show`.
- RFC 7636 PKCE S256 authorization code flow (`login.browser`) and step-by-step `login.Attempt` (`start`, `url`, `redirect_uri`, `port`, `wait`, `redeem`, `close`) over an event-driven loopback listener (RFC 8252) with RFC 9207 `iss` verification, `Prompt`, and `Browser` (`Browser.System`, `Browser.Never`).
- RFC 8628 device authorization flow (`login.device`), including Google's `verification_url` field and HTTP 428 pending responses.
- RFC 8414 and OpenID Connect metadata discovery (`login.discover`).
- Shareable `Store` and `StoreBackend` services, `FileStore(path)` with `0600` atomic durable writes, `0700` directory creation, symlink preservation, unknown-member preservation, and cancellable file locking, plus `MemoryStore()` and `CoordinatedStore()` for custom `StoreBackend` layers.
- Single-flight proactive refresh (`login.token`, `login.token_with`) and refusal renewal (`login.renew`, `login.renew_with`) with cross-process locking, cancellation shielding for in-flight refreshes, shared failure propagation, writability pre-checks, and concurrent sign-in/logout precedence.
- RFC 7009 token revocation and local record removal (`login.logout`).
- Origin-scoped `login.Authorized` `http.Client` layer with single-refresh 401 retry and deduplicated batch renewal.
