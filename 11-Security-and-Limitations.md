# 11. Security & Limitations

## Security Controls (`SecurityPolicy`)

1. **SHA-256 Integrity**: When `verifyHashes = true` (default), `RepoLoader` verifies both `manifest.json` against `index.json`'s `manifest.sha256` and `index.js` against `manifest.entry.sha256`.
2. **Host Allowlist (`allowedHosts`)**: Every `fetchv2` and `pagev2` URL is checked against `manifest.allowedHosts` (supporting exact hosts and `*.domain` wildcards). HTTP/HTTPS schemes only (`javascript:`, `file:`, etc. are rejected).
3. **Redirect Validation**: Redirects are re-checked to ensure the final host is in `allowedHosts` or shares the same base domain (`SecurityPolicy.isSameBaseDomain`).
4. **Resource Caps**: Enforces `maxScriptBytes` (default `512 KiB`), `maxResponseBytes` (default `16 MiB`), `maxConcurrentRequests`, and `timeoutMilliseconds` (default `30s`).
5. **Capability Gating**: Modules cannot call `pagev2` unless `"interactivePage"` is declared in `manifest.capabilities`.

## Current Limitations

- **`pagev2` Requires a Host `PageBridge`**: `book-kit` is headless and does not bundle a `WebView`. Sources that rely on `pagev2` (e.g., `MangaFire`, `OceanofPDF`) require the host app to provide a `PageBridge`.
- **Cloudflare / Anti-Bot**: Modules whose upstream websites enforce strict TLS fingerprinting or Cloudflare JS challenges (e.g., `Atsu`, `MGRead`, `Comic Growl`) will return HTTP `403` from `OkHttpFetchBridge` unless handled via a `WebView`-backed `PageBridge` or custom `FetchBridge`.
- **No Built-In Downloader**: `book-kit` returns normalized URLs and headers; offline chapter downloading is left to the host app.

→ Next: [12. Development & Testing](12-Development-and-Testing)
