# 02. Architecture

`synthetiq-book-kit` is structured into five focused layers inside package `dev.synthetiq.bookkit`:

```text
+-------------------------------------------------------------------+
|                        Host Android App                           |
|  (Jetpack Compose / ViewModel / Coil / Custom WebView PageBridge) |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|                         BookKit Manager                           |
|  - Catalog caching & filtering (getCatalog, refreshCatalog)       |
|  - Source lifecycle & caching (loadSource, unloadSource, close)   |
|  - Parallel search (searchAll)                                    |
+----------------+---------------------------------+----------------+
                 |                                 |
                 v                                 v
+---------------------------------+ +-------------------------------+
|           RepoLoader            | |          BookSource           |
| - Reads index.json / manifest   | | - QuickJS VM (quickjs-kt)     |
| - Verifies SHA-256 hashes       | | - JsPolyfills (URL, atob...)  |
| - Validates schemas             | | - ResultNormalizers (JSON->KT)|
+----------------+----------------+ +---------------+---------------+
                 |                                  |
                 v                                  v
+-------------------------------------------------------------------+
|                     Policy & Network Bridges                      |
|  - SecurityPolicy (allowedHosts, isSameBaseDomain, sha256Hex)     |
|  - OkHttpFetchBridge (per-host CookieJar, Semaphore, limits)      |
|  - FallbackDohDns (System DNS 1.5s timeout -> 8.8.8.8 / 1.1.1.1)  |
|  - GuardedPageBridge (delegates pagev2 to host PageBridge)        |
+-------------------------------------------------------------------+
```

## Module Structure

| File | Responsibility |
| --- | --- |
| `BookKit.kt` | High-level manager (`BookKit`, `BookKitConfig`) |
| `BookKitException.kt` | Structured `BookKitException` & `ErrorCode` enum |
| `loader/RepoLoader.kt` | Remote/local `index.json`, `manifest.json`, and `index.js` loader |
| `runtime/BookSource.kt` | QuickJS instance, `asyncFunction` bridges, and typed handler methods |
| `runtime/JsPolyfills.kt` | `URL`, `URLSearchParams`, `TextEncoder`, `TextDecoder`, `atob`, `btoa`, `console`, `fetchv2`, `pagev2`, `reportProgress` |
| `runtime/ResultNormalizers.kt` | Converts dynamic JS JSON payloads into strongly typed Kotlin models |
| `bridge/ModuleBridges.kt` | `OkHttpFetchBridge` and `GuardedPageBridge` |
| `bridge/FallbackDohDns.kt` | System DNS with fast timeout + DoH fallback |
| `policy/SecurityPolicy.kt` | Host allowlist, same-base-domain redirect check, SHA-256, schema validation |
| `model/*.kt` | `CatalogModels`, `MediaModels`, `BridgeModels` |

→ Next: [03. Installation & Setup](03-Installation-and-Setup)
