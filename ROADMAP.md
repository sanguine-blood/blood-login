# Roadmap

- [ ] Dynamic client registration (RFC 7591)
  Adds `login.register(endpoint, request)` over `http.Client` with https/loopback validation, 1 MiB response cap, and no redirects.
  Done when tests cover registration success, error responses with control-character stripping, redirect refusal, and secret redaction for returned `client_secret`.

- [ ] OAuth 2.0 protected resource metadata discovery (RFC 9728)
  Adds `login.discover_resource(resource_url)` reading `/.well-known/oauth-protected-resource` (including path insertion) and `WWW-Authenticate` `resource_metadata` header parsing for MCP clients.
  Done when tests cover root and path resources, authorization server list extraction, resource mismatch rejection, and redirect refusal.

- [ ] Pushed Authorization Requests (RFC 9126)
  Adds optional `par_url` on `Provider` so `Attempt.start` and `browser` push authorization parameters before building the authorize URL with `request_uri`.
  Done when tests cover PAR exchange, expiry handling, error responses, and secret redaction.

- [ ] Demonstrating Proof-of-Possession (DPoP, RFC 9449)
  Supports DPoP key binding and nonce retry on token endpoints and in `Authorized`.
  Done when tests cover proof JWT creation, nonce challenges, and sender-constrained token attachment.

- [ ] ID token verification
  Adds optional JWK set discovery and signature/claims verification for `Token.id` using `iss`, `aud`, `exp`, and `nonce`.
  Done when tests cover valid and invalid signatures, wrong issuer/audience, and expired ID tokens.

- [ ] System keychain store layers
  Adds optional macOS Keychain and Linux Secret Service `Store` layers without adding capabilities to programs that use `FileStore`.
  Done when tests verify round-trip storage, removal, and absence of leaked secrets on both platforms.

- [ ] Windows support
  Adds Windows browser launching, file permission handling, and advisory locking for `FileStore`.
  Done when the full test suite passes on Windows.
