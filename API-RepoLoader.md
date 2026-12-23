# RepoLoader & LoadOptions

Package: `dev.synthetiq.bookkit.loader`

## `LoadOptions`

```kotlin
data class LoadOptions(
    val verifyHashes: Boolean = true,
    val enforceHostAllowlist: Boolean = true,
    val enableCookieJar: Boolean = true,
    val okHttpClient: OkHttpClient = BookKit.defaultOkHttpClient(),
    val fetchBridge: FetchBridge? = null,
    val pageBridge: PageBridge? = null,
    val progressCallback: ProgressCallback? = null,
    val expectedScriptSha256: String? = null,
)
```

## `RepoLoader` Methods

| Method | Description |
| --- | --- |
| `resolveAssetLocation(repoLocation, relativePath): String` | Resolves an HTTP(S) URL or local `File` path relative to `repoLocation`. |
| `suspend fun readBytes(repoLocation, relativePath, okHttpClient): ByteArray` | Fetches raw bytes from HTTP(S) or local disk. |
| `suspend fun loadCatalogIndex(repoLocation, okHttpClient): CatalogIndex` | Loads, parses, and validates `index.json`. |
| `fun filterCatalog(entries, filter): List<CatalogEntry>` | Filters `CatalogEntry` items by `CatalogFilter`. |
| `suspend fun loadModuleFromSource(manifestInput, scriptSource, options): BookSource` | Validates manifest/hash and creates a `BookSource` from source text. |
| `suspend fun loadModuleFromRepo(repoLocation, idOrSlug, options, preloadedIndex): BookSource` | Resolves a module from `index.json`, verifies hashes, and loads it. |
