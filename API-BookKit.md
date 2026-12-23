# BookKit & BookKitConfig

## `BookKitConfig`

```kotlin
data class BookKitConfig(
    val repoUrl: String = BookKit.DEFAULT_REPO_URL,
    val verifyHashes: Boolean = true,
    val enforceHostAllowlist: Boolean = true,
    val enableCookieJar: Boolean = true,
    val okHttpClient: OkHttpClient = BookKit.defaultOkHttpClient(),
    val fetchBridge: FetchBridge? = null,
    val pageBridge: PageBridge? = null,
    val progressCallback: ProgressCallback? = null,
)
```

## `BookKit`

Implements `java.io.Closeable`.

| Method | Description |
| --- | --- |
| `suspend fun refreshCatalog(): CatalogIndex` | Fetches and caches `index.json` from `config.repoUrl`. |
| `suspend fun getCatalog(filter: CatalogFilter? = null): List<CatalogEntry>` | Returns cached (or freshly fetched) catalog entries matching `filter`. |
| `fun resolveIconLocation(entry: CatalogEntry): String?` | Resolves full URL or local file path for `entry.icon?.path`. |
| `suspend fun loadSource(idOrSlug: String, overrides: LoadOptions? = null): BookSource` | Loads and caches a `BookSource` by `id`, `familyID`, or folder slug. |
| `suspend fun loadFromSource(manifest: ModuleManifest, scriptSource: String, verifyHash: Boolean = false): BookSource` | Loads an in-memory module and caches it. |
| `fun getLoadedSource(idOrSlug: String): BookSource?` | Returns a cached `BookSource` if already loaded. |
| `fun listLoadedSources(): List<BookSource>` | Lists all unique loaded `BookSource` instances. |
| `fun unloadSource(idOrSlug: String): Boolean` | Removes and closes a cached `BookSource`. |
| `suspend fun searchAll(query: String, sourceIds: List<String>? = null, page: Int = 1): List<SourceSearchResult>` | Searches multiple sources in parallel. |
| `override fun close()` | Closes all loaded `BookSource` QuickJS runtimes. |

### Companion

- `BookKit.DEFAULT_REPO_URL` = `"https://raw.githubusercontent.com/Synthetiq-HQ/synthetiq-manga-sources/main"`
- `BookKit.defaultOkHttpClient()` — Returns an `OkHttpClient` configured with `FallbackDohDns`.
