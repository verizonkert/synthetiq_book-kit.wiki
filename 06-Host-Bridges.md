# 06. Host Bridges (`fetchv2` & `pagev2`)

Modules communicate with the network and browser through two host bridges.

## 1. `OkHttpFetchBridge` (`fetchv2`)

Every `fetchv2(url, headers, method, body, options)` call from JS is routed to `OkHttpFetchBridge`:

- **Host Allowlist**: Validates `url` against `manifest.allowedHosts` (supports wildcards like `*.example.com`).
- **Redirect Validation**: Follows redirects when `options.followRedirects` is `true`, and verifies the final redirected host is either in `allowedHosts` or shares the same base domain (`SecurityPolicy.isSameBaseDomain`, e.g., `w47.site.com` → `w49.site.com`).
- **Default `User-Agent`**: Injects a mobile Chrome `User-Agent` if the module did not provide one, preventing HTTP `403` blocks from `okhttp/4.x` default headers.
- **Per-Host Cookie Jar**: Automatically stores `Set-Cookie` headers per host and attaches `Cookie` on subsequent requests (when `enableCookieJar = true` and `options.implicitCookies = true`).
- **Concurrency & Size Limits**: Uses a `Semaphore(manifest.limits.maxConcurrentRequests)` and truncates bodies exceeding `manifest.limits.maxResponseBytes` / `options.maxBytesHint` (`bodyDropped = true`).

## 2. `FallbackDohDns`

Android emulators frequently have broken or stalled system DNS (`/fec0::3`). `BookKit.defaultOkHttpClient()` uses `FallbackDohDns`:
1. Checks an in-memory 5-minute DNS cache.
2. Tries `Dns.SYSTEM.lookup(hostname)` with a **1.5s** timeout.
3. Falls back to DNS-over-HTTPS JSON endpoints (`https://8.8.8.8/resolve` and `https://1.1.1.1/dns-query`).

## 3. `GuardedPageBridge` (`pagev2`)

Modules that require a real browser (e.g., `MangaFire`, `OceanofPDF`) declare `"interactivePage"` in `manifest.capabilities` and call `pagev2(task)`.
- If `"interactivePage"` is missing from `manifest.capabilities`, `GuardedPageBridge` throws `ErrorCode.CAPABILITY_REQUIRED`.
- If no `PageBridge` is configured in `BookKitConfig`, it throws `ErrorCode.PAGE_BRIDGE_REQUIRED`.
- Host apps can supply an offscreen `android.webkit.WebView` implementation via `BookKitConfig(pageBridge = ...)`.

→ Next: [07. Source Management (BookKit)](07-Source-Management)
