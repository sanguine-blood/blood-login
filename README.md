# blood-login

OAuth 2.0 login for [Blood](https://github.com/anomalyco/blood) command-line programs. It signs in through a browser with PKCE S256 or with a device code, keeps tokens in a private `0600` JSON file, refreshes tokens safely across concurrent tasks and processes, revokes tokens on logout, and attaches bearer tokens to requests for named origins. Pure Blood, no FFI.

HTTP goes through `http.Client`, so a program can run `login` over `http.Client.Live` or another `http.Client` layer. It runs on macOS and Linux. The [changelog](CHANGELOG.md) names the release of Blood that each version was tested with.

## Install

Use Blood 0.0.23. Copy the dependencies and the grants to your `package.blood` and run `blood pkg lock`. In a workspace the grants belong in `workspace.blood`.

```blood
Package {
    name: "demo"
    entry: "demo.main"
    deps: [
        Dep { name: "login", source: .Git { url: "github:sanguine-blood/blood-login@v0.1.1" }, caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
    ]
    grants: [
        Grant { via: ["http", "schedule"], caps: [.Clock] }
        Grant { via: ["http", "tls"], caps: [.Fs] }
        Grant { via: ["http", "tls.io"], caps: [.Fs, .Net] }
    ]
}
```

The library ships no printing layer for `Prompt`, because Blood requires every dependent package to grant every capability used anywhere in a package. Programs provide their own three-line `Prompt` layer so headless callers do not need `.Stdio`.

## Use

```blood
/// Signs in through the browser, saves the token in a private file, and fetches a protected URL.
namespace demo

layer StderrPrompt: login.Prompt needs { std.sys.Stdio } {
    fn show(step: login.Step) { std.sys.Stdio.eprintln(std.text.show(step)) }
}

pub fn main() fails { login.Error, http.ClientError, std.sys.IoError } {
    provide { std.sys.Host, std.tasks.PoolTasks, http.DnsLookup, http.Client.Live, StderrPrompt, login.Browser.System } {
        let store_path = std.os.args().get(0) ?? "tokens.json"
        let api_url = std.os.args().get(1) ?? "https://api.example.com/me"
        let provider = login.Provider {
            authorize_url: "https://auth.example.com/oauth/authorize",
            token_url: "https://auth.example.com/oauth/token",
            client_id: "example-cli",
            scopes: ["openid", "profile"],
        }
        let origin = login.Origin.parse(api_url)?
        provide { login.FileStore(store_path) } {
            let tok = login.browser(provider, login.BrowserOptions { app_name: "demo" })?
            login.Store.save("default", tok)?
            let cfg = login.AuthorizedConfig { provider: provider.clone(), account: "default", origins: [origin] }
            provide { login.Authorized(cfg) } {
                let resp = http.Client.get(api_url)?.filter_status_ok()?
                std.sys.Stdio.write_out(resp.text()?)?
            }
        }
    }
}
```

This is `examples/demo`. In a checkout, `blood pkg fetch` gets what it depends on and `blood run demo.main -- tokens.json https://api.example.com/me` runs it.

## ChatGPT provider

Here is a `login.Provider` configured for OpenAI's ChatGPT OAuth client, with port `1455` and fallback port `1457` on `localhost`, its refresh-error codes in `login_needed`, and `revoke_url` left empty:

```blood
/// Checks the ChatGPT OAuth login in a private store without contacting the network.
namespace demo.chatgpt

pub fn chatgpt_provider() -> login.Provider {
    login.Provider {
        authorize_url: "https://auth.openai.com/oauth/authorize",
        token_url: "https://auth.openai.com/oauth/token",
        client_id: "app_EMoamEEZ73f0CkXaXp7hrann",
        scopes: ["openid", "profile", "email", "offline_access"],
        redirect: login.Redirect { host: .Localhost, ports: [1455u16, 1457u16], path: "/auth/callback" },
        login_needed: ["invalid_grant", "refresh_token_expired", "refresh_token_reused", "refresh_token_invalidated"],
    }
}

pub fn main() fails { login.Error } {
    provide { std.sys.Host, std.tasks.PoolTasks } {
        let store_path = std.os.args().get(0) ?? "auth.json"
        let prov = chatgpt_provider()
        provide { login.FileStore(store_path) } {
            match login.Store.load("openai-codex")? {
                .Some(_) => std.sys.Stdio.eprintln("stored login present for ${prov.client_id}")
                .None => std.sys.Stdio.eprintln("no stored login for ${prov.client_id}")
            }
        }
    }
}
```

This program is in `examples/demo` too, as `demo.chatgpt.main`.

## Flows and API

- `login.browser(provider, options)` runs the RFC 7636 PKCE S256 authorization code flow over a loopback listener (RFC 8252). It opens the browser through `Browser`, shows the URL through `Prompt`, and returns a `Token` without saving it.
- `login.Attempt` (`start`, `url`, `redirect_uri`, `port`, `wait`, `redeem`, `close`) splits the browser flow into steps for programs with their own interface, needing neither `Browser` nor `Prompt`. `Attempt` is linear and must be closed with `Attempt.close(move attempt)`. `Attempt.redeem(callback_url)` validates a pasted address with the same checks as the listener and ends a concurrent `wait` if another task is waiting. Each `wait` counts time queued behind another listener toward its callback timeout. A local timeout or cancellation leaves the attempt available for a later `wait` or `redeem`.
- `login.device(provider, options)` runs the RFC 8628 device authorization flow, including Google's `verification_url` field and HTTP 428 pending response. Explicit terminal OAuth errors end polling even on HTTP 428. Polling respects the full interval through expiry and backs off on each timeout, returning `Error.TimedOut` if the delay cannot increase within `max_backoff_secs`. It returns a `Token` without saving it.
- `login.discover(issuer)` (or `login.discover(issuer, timeout_ms)`) fetches RFC 8414 authorization server metadata first and falls back to OpenID Connect Discovery on 404 or 405, validating the `issuer` and endpoints. `Discovery.provider(client_id)` builds a `Provider` and forwards `iss_parameter_supported` to `Provider.require_iss`.
- `login.token(provider, account)` and `login.token_with(provider, account, timeout_ms)` return the stored token, refreshing it 60 seconds before expiry. `login.renew(provider, account, refused)` and `login.renew_with(...)` return a newer stored token if one already replaced `refused`, and otherwise refresh once, including for tokens without a known expiry. Both need only shareable services (`Store`, `http.Client`, `std.sys.Clock`, `std.tasks.Tasks`) so they run inside `fork` and `PoolTasks`.
- `login.logout(provider, account)` revokes the refresh token (or access token if there is none) per RFC 7009 when `provider.revoke_url` is set, then removes the local record even if revocation failed.
- `login.Authorized(config)` wraps `http.Client`, attaches the account's bearer token only to requests matching `config.origins` (scheme, host, and port) that do not already set `Authorization`, refreshes once and repeats once on HTTP 401, and coalesces batch 401 refreshes in `execute_all`. For all streaming `read_body` and `close_body` failures, the layer preserves typed errors and status but suppresses free-form text, URLs, headers and response bodies. An open stream can outlive its credentials.
- `login.MemoryStore()` is a shareable in-memory `Store` with single-flight refresh coordination. Custom store layers implement `login.StoreBackend` (`load`, `save`, `remove`, `list`, and `update`, plus optional `check_writable`, `lock_refresh`, and `unlock_refresh` hooks for cross-process coordination) and are wrapped with `login.CoordinatedStore()` to provide `Store`, adding in-process single-flight coalescing, failure sharing, token validation, and rejected-refresh-token tracking. Cross-process `.state` commit coordination is built into `FileStore(path)`.

## Types, services, and errors

`Provider` configures an OAuth server: `token_url` and `client_id` are required; `authorize_url`, `device_url`, `revoke_url`, and `issuer` default to `""`; `client_secret` defaults to `.None`; `secret_in` defaults to `.Body` (or `.Basic` for HTTP Basic authentication); `scopes`, `authorize_params`, `token_params` (non-secret extra token-endpoint parameters such as RFC 8707 `resource` or `audience`), and `secret_token_params` (`Vec<(str, Secret)>` for confidential token-endpoint parameters such as `client_assertion`) default to empty lists; `redirect` defaults to `Redirect { host: .Ip, ports: [], path: "/callback" }` (any free port on `127.0.0.1`, or `.Localhost` for both `127.0.0.1` and `::1`, falling back to `127.0.0.1` only on IPv4-only hosts where IPv6 loopback is unavailable); `login_needed` defaults to `["invalid_grant"]`; `require_iss` defaults to `false` (when `true` with a non-empty `issuer`, browser callbacks must carry a matching `iss` parameter).

Endpoint queries can include extensions such as `tenant`. Reserved names like `state` on the authorization URL and `grant_type` on the token URL are rejected even when percent-encoded. To request a token scope, use a single `scope` form field across `token_params` and `secret_token_params`. Repeated `resource` fields are supported. When the token response omits `scope`, `Token.scopes` reflects the request. A refresh without an explicit scope inherits the stored scopes.

`Token` holds `access: Secret`, `refresh: Option<Secret>`, `id: Option<Secret>`, `kind: str` (`"Bearer"`), `scopes: Vec<str>`, and `expires: Option<std.time.Timestamp>`. `Secret.new(text)` wraps a secret value and `secret.reveal()` returns its text. `BrowserOptions` takes `app_name: str = ""` (rendered as `"this application"` on callback pages when empty), `timeout_ms: u64 = 300_000`, and `token_timeout_ms: u64 = 20_000`. `DeviceOptions` takes `token_timeout_ms: u64 = 20_000` and `max_backoff_secs: u64 = 60`. `AuthorizedConfig` takes `provider: Provider`, `account: str`, `origins: Vec<Origin>` (parsed with `Origin.parse(url)` and inspected with `Origin.scheme`, `Origin.host`, and `Origin.port`), and `token_timeout_ms: u64 = 20_000`.

`Browser` has `fn open(url: str) -> bool`, with built-in layers `Browser.System` and `Browser.Never`. `Prompt` has `fn show(step: Step)`, where `Step` is `.OpenUrl { url, opened }` or `.DeviceCode { verification_uri, verification_uri_complete, user_code, expires_in_secs }` and implements `std.Show`. `Store` provides `load`, `save`, `remove`, `list` (returning `Vec<AccountInfo>`), and atomic `update(account, change)` with `StoreAction` (`.Keep`, `.Save { token }`, `.Remove`).

`Error` has variants `InvalidConfig { detail }`, `Cancelled`, `TimedOut { detail }`, `Denied { code, description }`, `Expired`, `OAuth { code, description, status }`, `LoginNeeded { account, reason }`, `Http { detail }`, `Protocol { detail }`, `Store { path, detail }`, `BindFailed { ports, detail }`, and `RevokeFailed { detail }`.

## Stacking and testing

Place `http.Client.Redirects` outside (to the right of) `login.Authorized` in `provide`, as in `provide { http.Client.Live, login.Authorized(cfg), http.Client.Redirects(rcfg) }`. Do not place `http.Client.Redirects` underneath `login.browser`, `login.device`, `login.token`, `login.renew`, `login.discover`, `login.logout`, or `login.Authorized`: an inner redirect layer follows 307 redirects before `login` sees the 3xx response and refuses it. If you also stack `http.Client.Retry` (with its default `retry_non_idempotent: false`), place it inside (to the left of) `login.Authorized` rather than outside it so permanent `login.Error` failures (such as `LoginNeeded`, `InvalidConfig`, or `Store`, mapped through `http.RequestError.Transport`) are not retried on idempotent requests.

In-flight callers waiting on the same refresh share a single network attempt and its failure. Once that refresh finishes, a later call to `token` or `renew` starts a fresh attempt unless the refresh token failed with a code in `login_needed` (which is remembered until the stored record changes).

`http.Client.Live` refuses plain `http://` URLs and private IP addresses. Tests against a local loopback server can provide `http.Client.Reactor(http.ClientReactorConfig { allow_http: true, allow_private_ips: true })` alongside `http.DnsLookup`.

## Store files and locks

`login.FileStore(path)` stores all accounts in one JSON file with format `"login": 1` and mode `0600` (creating missing parent directories with mode `0700`). If `path` is a symbolic link, the link stays in place and writes update its target. Unknown top-level and per-account JSON members survive rewrites. A damaged file or one with an unknown `login` version fails with `Error.Store` naming `path` and is never overwritten. The encoded store is limited to 16 MiB. An oversized save returns `Error.Store` and leaves the previous file intact. `Token.id` is never written to disk.

Account names may be any text and never appear directly in filenames. Beside the resolved store file `<target>` (with filename `<leaf>`), `FileStore` creates these sibling files:

- `<target>.lock`: exclusive advisory lock held only while reading, updating, and replacing the store file, never during network requests.
- `<target>.refresh-<16-hex>.lock`: per-account refresh lock keyed by the first 16 lowercase hex digits of `SHA-256(account)`, held across a refresh so two processes do not spend the same refresh token.
- `<target>.refresh-<16-hex>.state`: `0600` cross-process refresh coordination state holding a monotonic generation counter and SHA-256 hashes (never raw tokens) so waiting processes can consume a just-committed refresh once; this file may remain after logout.
- `.<leaf>.blood-tmp-<pid>-<n>` (and `.<leaf>*.blood-tmp-*` for `.state`): temporary `0600` files staged by `std.sys.Fs.write` before atomic rename.
- `<target>.probe.lock`: short-lived `0600` file created and removed by `check_writable` before a refresh begins.

Programs that restrict file tools from reading credential files should exclude `<target>`, `<target>.lock`, `<target>.refresh-*.lock`, `<target>.refresh-*.state`, `<target>.probe.lock`, and `.<leaf>*.blood-tmp-*`.

## Security and limits

- `Secret` prints `<secret>` in `Show` and compares bytes in constant time. Tokens, authorization codes, PKCE verifiers, device codes, client secrets, and `Provider.secret_token_params` values never appear in `Show`, errors, prompts, or listener HTML pages, even if a server echoes them back in an error body.
- Every URL in `Provider`, `discover`, and `Origin.parse` must use `https`, except `http` on loopback (`127.0.0.0/8`, `localhost`, `::1`) for local tests. Fragments (`#...`) are rejected.
- Only a `GET` request to the exact redirect path with a single matching `Host` header, size at most 16 KiB (including any declared `Content-Length`, with no `Transfer-Encoding`), and the matching `state` can end the browser callback wait; everything else gets an escaped HTML error page with `Cache-Control: no-store`, `Referrer-Policy: no-referrer`, and `Content-Security-Policy: default-src 'none'`, and changes nothing.
- `login.logout` still removes the local record when remote revocation fails or the caller's scope is cancelled (bounded at 500 ms when cancelled so a wedged external store lock cannot hang forever, returning `Error.TimedOut` if the lock cannot be acquired in time), and otherwise reports `Error.Cancelled` or `Error.RevokeFailed`.
- Requests to token, device, and revocation endpoints refuse redirects, cap responses at 1 MiB, send `Connection: close`, and strip control and bidirectional formatting characters from server error codes, descriptions, and scopes.
- A refresh that has started runs to completion and saves its result even if the caller's scope is cancelled, bounded by its timeout (default 20 seconds). Transport cancellation ends the shared attempt without replaying the request. If the access token expires before delivery, the refresh token rotation is still saved and the caller receives `Error.TimedOut`. Tasks waiting on another task's refresh return `Error.Cancelled` immediately when cancelled.
- There is no support for ID token signature verification, DPoP, pushed authorization requests, dynamic client registration (RFC 7591), protected resource metadata (RFC 9728), system keychains, or Windows.

## Licence

MIT, see [LICENSE](LICENSE).
