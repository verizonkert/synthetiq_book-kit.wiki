# 07. Source Management (`BookKit`)

`BookKit` is the main entry point for managing the catalog and loaded `BookSource` instances. It implements `java.io.Closeable` so all QuickJS runtimes can be disposed cleanly when your `ViewModel` or `Application` shuts down.

## Initialization

```kotlin
val kit = BookKit(
    BookKitConfig(
        repoUrl = BookKit.DEFAULT_REPO_URL,
        verifyHashes = true,
        enforceHostAllowlist = true,
        enableCookieJar = true,
        okHttpClient = BookKit.defaultOkHttpClient(),
        fetchBridge = null,
        pageBridge = null,
        progressCallback = null,
    )
)
```

## Caching & Lifecycle

- `refreshCatalog()` — Forces a fresh download of `index.json` and updates the cache.
- `getCatalog(filter)` — Uses the cached `CatalogIndex` if available (or fetches it once) and applies `CatalogFilter`.
- `loadSource(idOrSlug)` — Loads and caches the `BookSource` by `id`, `familyID`, or folder slug. Subsequent calls return the cached instance.
- `loadFromSource(manifest, scriptSource, verifyHash)` — Loads an in-memory module directly.
- `getLoadedSource(idOrSlug)` / `listLoadedSources()` — Inspect currently loaded sources.
- `unloadSource(idOrSlug)` — Removes the source from memory and calls `close()` on its QuickJS VM.
- `close()` — Closes all loaded `BookSource` instances.

## Multi-Source Parallel Search

`searchAll(query, sourceIds, page)` searches multiple sources concurrently using `coroutineScope` + `async` + `awaitAll`, returning `List<SourceSearchResult>` where each item captures either `result` or `error` without failing the whole batch.

→ Next: [08. Source API (BookSource)](08-Source-API)
