# Troubleshooting

### `NETWORK_ERROR: Unable to resolve host "raw.githubusercontent.com"`
- **Cause**: Android emulator DNS (`/fec0::3`) often fails to resolve external domains.
- **Solution**: Ensure you use `BookKit.defaultOkHttpClient()` (enabled by default in `BookKitConfig`), which includes `FallbackDohDns` (`8.8.8.8` / `1.1.1.1` DoH fallback). Also use `BookKit.defaultOkHttpClient()` for Coil's `ImageLoader`.

### `HASH_MISMATCH` when loading from a local `git clone` on Windows
- **Cause**: Git on Windows may convert `LF` to `CRLF`, changing file SHA-256 hashes.
- **Solution**: Set `verifyHashes = false` in `BookKitConfig` when testing against a local Windows checkout. Keep `verifyHashes = true` for remote HTTPS repos.

### `PAGE_BRIDGE_REQUIRED`
- **Cause**: The module declares `"interactivePage"` and calls `pagev2()`, but no `pageBridge` was passed in `BookKitConfig`.
- **Solution**: Implement `PageBridge` with an offscreen `WebView`. See [Interactive pagev2 (WebView)](Example-WebView-PageBridge).

### Cover images or pages not loading in Coil
- **Cause**: Image CDNs often block requests without a browser `User-Agent` or matching `Referer`.
- **Solution**: Add a `User-Agent` interceptor to Coil's `OkHttpClient` and pass `Referer` from `page.headers` or `manifest.baseURL`. See [Sample App & Compose Integration](10-Sample-App-and-Compose).

### Upstream HTTP `403` / `451` / `522`
- **Cause**: Returned by the target website itself (e.g., Cloudflare challenge or geo/legal block), not `book-kit`.
- **Solution**: Test with a known healthy source such as `weebcentral-v2`, `mangakatana`, `asura-scans`, or `inkora`.
