# blood-login

OAuth 2.0 login for command-line programs: signs in through the browser or with a device code, keeps tokens in a private file, refreshes tokens safely across tasks and processes, and attaches them to requests for named origins. The package and its namespace are called `login`, and `workspace.blood` pins the toolchain. Pure Blood, no FFI. `blood guide` explains the language.

## Commands

```sh
scripts/gates.sh            # all of these and the checks of its own, side by side
blood check
blood lint login demo
bandage --fail-on warn
blood test                  # also with --release, --asan and --tsan
```

A change is finished when `scripts/gates.sh` passes. `blood check` does not lower code, so it misses what `blood test` finds. `PATH` needs `$HOME/.blood/bin` and `$HOME/.local/bin`.

After changing the toolchain pin in `workspace.blood`, run `blood pkg update` and commit the regenerated `package.lock` with the pin. Check that the `.Blood` dependencies resolve to the matching release tag and review any changes to transitive dependencies or capabilities before running the gates.

For releases, tag the verified release commit with an annotated `v<version>` tag. Each GitHub release includes `SHA256SUMS` and archives for macOS ARM64, Linux ARM64 and Linux x86-64. Each archive contains the tagged source under `src/`, both compiled examples under `bin/`, Blood's license notices and a short guide. Smoke-test the packaged examples with synthetic data, verify downloaded artifacts against the checksums and check the README install example against the public tag.

## Layout

- `types.blood` defines `Secret` (constant-time equality, `<secret>` in `Show`), `Provider`, `Redirect`, `Token`, `AccountInfo`, `StoreAction`, and `Error`.
- `redact.blood` implements text sanitization and linear-time non-reentrant secret redaction (`sanitize_text`, `redact_text`, `text_contains_secret`) across raw, arbitrary percent-encoded (`%HH`), and form-encoded (`+`) representations.
- `protocol.blood` and `protocol_parse.blood` implement PKCE S256 (RFC 7636), state generation, URL validation (https or loopback only, no fragments), form encoding, client authentication in body or HTTP Basic, token/device/revocation POST requests (`Connection: close`, 1 MiB cap, redirects refused), and JSON response and error parsing.
- `discover.blood` implements RFC 8414 authorization server metadata discovery with OpenID Connect Discovery fallback, validating `issuer` and endpoints and forwarding `authorization_response_iss_parameter_supported` to `Provider.require_iss`.
- `listener.blood` and `listener_http.blood` implement the event-driven loopback HTTP callback listener (RFC 8252): bind `127.0.0.1` (and `::1` for `.Localhost`, with IPv4-only fallback when IPv6 loopback is absent), serve connections through a bounded pool of at most 64 reusable workers with 16-connection accept batches and a 10 s per-connection read limit, enforce strict HTTP/1.x parsing (16 KiB limit including `Content-Length`, no `Transfer-Encoding`), exact path/host/state/RFC 9207 `iss` checks, secret redaction on callback errors, and escaped self-contained HTML pages with security headers.
- `browser.blood` implements `Browser` (`Browser.System`, `Browser.Never`), `Prompt`, `Step`, `Attempt` (`start`, `url`, `redirect_uri`, `port`, `wait`, `redeem`, `close`), and `browser(...)`.
- `device.blood` implements the RFC 8628 device authorization grant flow, including Google's `verification_url` field and HTTP 428 pending responses.
- `store.blood` and `store_state.blood` define the `StoreBackend` and shareable `Store` services and `FileStore(path)` with `0600` atomic writes, `0700` parent creation, symlink and unknown-member preservation, non-regular lock/state rejection, writability probing, cancellable advisory file locks, and cross-process `.state` commit persistence.
- `memory_store.blood` provides `MemoryStore()` and `CoordinatedStore()` (wrapping custom `StoreBackend` layers with in-process single-flight coalescing, failure sharing, token validation, and rejected-refresh-token tracking).
- `refresh_hub.blood` and `refresh.blood` implement `RefreshHub` single-flight state, token commit fingerprinting, and `token`, `token_with`, `renew`, and `renew_with`: 60-second leeway, single-flight coalescing and failure sharing, cancellation-shielded in-flight refresh execution, full-`Token` CAS updates, and concurrent sign-in/logout precedence.
- `logout.blood` implements RFC 7009 token revocation followed by local record removal (bounded at 500 ms under cancellation so a wedged external store lock cannot hang forever).
- `authorized.blood` provides `Origin` and the `Authorized` `http.Client` middleware layer: origin-scoped bearer attachment, caller header preservation, single-refresh 401 retry, batch deduplication in `execute_all`, and request header zeroization.
- `provider_tests.blood` holds the scripted loopback HTTP server shared by the test suite; the other `*_tests.blood` files test each module and its edge cases.
- `examples/demo` holds the two programs in the README (`demo.main` and `demo.chatgpt.main`). The `readme` gate compares them and the `package.blood`/`workspace.blood` blocks with `README.md`.

## Invariants

- Tokens, authorization codes, PKCE verifiers, device codes, client secrets, and `Provider.secret_token_params` values never appear in `Show`, errors, prompts, or listener pages, even when echoed back by a server in raw or percent-encoded form. Outgoing request buffers and form pairs are zeroized before release.
- Text from outside (server error codes, descriptions, scopes, account names, app names) passes through `sanitize_text` or `redact_text` (stripping control and bidirectional formatting characters). Use the same `html_escape` helper for callback page rendering and for checking whether escaping would reintroduce a secret.
- Use `std.url.push_with_query` for the first authorization field and `append_query_field` for subsequent fields. Authorization URLs and their secret checks use `.Percent` (spaces become `%20`). Form bodies use `.Form` (spaces become `+`). Keep duplicate fields in order.
- Reject reserved form names in endpoint queries after form decoding. Accept at most one `scope` across public and confidential token form parameters while allowing repeated `resource` fields. On successful token responses, explicit errors and recognized error codes take precedence over tokens. Ignore unrelated `code` extensions. An omitted scope inherits the requested scope or, on refresh without a scope request, the stored grant.
- Each `Attempt.wait` has one callback deadline including queue time. Keep the wake receiver alive across local cancellations and timeouts. The callback page acknowledges receipt while the terminal reports the exchange result.
- Device polls respect the full interval even near expiry. Keep live waits cancellable and advance the supplied clock for controlled waits. Blood's VM wait clock and `Clock.Test` can start at zero and advance independently. Increase the delay on every timeout or stop at the backoff cap. HTTP 428 must not mask terminal OAuth errors.
- Only a `GET` for the exact redirect path with a single matching `Host` header and matching `state` can end the wait for the browser (returning an error if `iss`, `error`, or `code` validation fails). Everything else gets an escaped error page and changes nothing.
- One refresh at a time for each account, across tasks and processes. Once begun it runs to its end inside a shielded scope and is stored with a full-`Token` CAS check, even if its caller was cancelled, because a rotating server may have already invalidated the old refresh token.
- Uncancelled followers waiting on a leader that was cancelled before starting the network request retry instead of failing with `Error.Cancelled`. Propagate transport cancellation to every caller without replaying the POST. Commit rotated credentials even when the access token expires before delivery and return `Error.TimedOut` in that case. A `renew` follower accepts a leader's result matching `refused` only when the leader genuinely refreshed and committed that exact `refused` token (e.g. a non-rotating server returning the same access token); otherwise it retries.
- No lock on the store file is held during a network request. Signing in or out during a refresh wins over the refresh, whether the refresh succeeds or fails.
- The store file has mode `0600` (in a `0700` directory when created) and is always whole. A damaged file or unknown format version fails with `Error.Store` naming the path and is never overwritten. Both reads and encoded writes have a 16 MiB limit. Reject oversized writes before changing file contents or permissions. Unknown JSON members survive rewrites. `Token.id` is never persisted.
- `Authorized` sends a token only to the origins it was given (scheme, host, and port) and never overwrites a caller-provided `Authorization` header. Suppress free-form errors on streaming reads and closes because the opaque body handle can outlive the credential. `http.Client.Redirects` belongs outside (to the right of) `Authorized` and never underneath OAuth endpoint calls.
- `package.blood` holds the version, and `README.md` repeats it as `blood-login@v<version>`, checked by `gate_version`.
- `CHANGELOG.md` starts with `## Unreleased`, and each version has one `## <version> - <date>` section beginning with `Tested with Blood <release>.` and lists under `### Added`, `### Breaking`, `### Changed`, or `### Fixed`, checked by `gate_changelog`.
- Files stay under 600 lines. Prose and comments are never wrapped by hand.
- No symbolic links in the repository. Blood neither loads nor fetches a package that has one, which is why `CLAUDE.md` is a regular file containing `@AGENTS.md`.
- Tests need no network other than loopback, ignore proxy environment variables, write temporary files under `TMPDIR` (never `/tmp`), and wait for events rather than polling sleeps.
