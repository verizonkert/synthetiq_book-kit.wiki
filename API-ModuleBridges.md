# ModuleBridges & FallbackDohDns

Package: `dev.synthetiq.bookkit.bridge`

## `OkHttpFetchBridge`

```kotlin
class OkHttpFetchBridge(
    private val manifest: ModuleManifest,
    private val okHttpClient: OkHttpClient,
    private val enforceHostAllowlist: Boolean = true,
    private val enableCookieJar: Boolean = true,
    private val customFetchBridge: FetchBridge? = null,
) : FetchBridge
```

- Enforces `SecurityPolicy.assertAllowedUrl` before dispatching requests.
- Limits concurrent calls via `Semaphore(max(1, manifest.limits.maxConcurrentRequests))`.
- Injects a mobile Chrome `User-Agent` if none is supplied.
- Manages an in-memory per-host `Cookie` jar (`ConcurrentHashMap`).
- Re-validates final redirected URLs against `allowedHosts` or `SecurityPolicy.isSameBaseDomain`.
- Truncates bodies exceeding `maxBytesHint` / `manifest.limits.maxResponseBytes`.

## `GuardedPageBridge`

```kotlin
class GuardedPageBridge(
    private val manifest: ModuleManifest,
    private val enforceHostAllowlist: Boolean = true,
    private val delegate: PageBridge? = null,
) : PageBridge
```

- Checks `manifest.capabilities.contains("interactivePage")`.
- Validates `task.url` against `manifest.allowedHosts`.
- Delegates to `delegate` or throws `ErrorCode.PAGE_BRIDGE_REQUIRED`.

## `FallbackDohDns`

Internal `okhttp3.Dns` implementation used by `BookKit.defaultOkHttpClient()`. Caches resolved A records for 5 minutes, tries `Dns.SYSTEM` with a `1500ms` timeout, and falls back to `https://8.8.8.8/resolve` and `https://1.1.1.1/dns-query`.
