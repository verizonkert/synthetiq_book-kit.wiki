# 04. Repository & Catalog System

`synthetiq-manga-sources` uses a loose-file repository layout (no `.apk` or `.zip` packages):

```text
index.json
modules/<slug>/manifest.json
modules/<slug>/index.js
modules/<slug>/icon.png
```

## Fetching & Filtering the Catalog

`BookKit.getCatalog(filter)` downloads (or reads from a local directory) `index.json`, validates it via `SecurityPolicy.validateCatalogIndex`, caches it in memory, and filters entries using `CatalogFilter`:

```kotlin
val entries = kit.getCatalog(
    CatalogFilter(
        contentTypes = setOf(ContentType.PAGE_IMAGES),
        language = "en",
        status = "active",
        releaseTrack = "stable", // optional
        contentRating = null,    // optional
    )
)
```

## Resolving Icons

Use `kit.resolveIconLocation(entry)` to get the full HTTPS URL (or local file path) for `entry.icon?.path`:

```kotlin
val iconUrl = kit.resolveIconLocation(entry)
```

## Module Resolution & Hash Verification

When calling `kit.loadSource("weebcentral-v2")`, `RepoLoader.loadModuleFromRepo`:
1. Matches `"weebcentral-v2"` against `entry.id`, `entry.familyID`, or the folder slug in `entry.manifest.path` (case-insensitive).
2. Fetches `manifest.json` and verifies its SHA-256 against `entry.manifest.sha256` (when `verifyHashes = true`).
3. Parses & validates `ModuleManifest` (`contractVersion == 1`).
4. Fetches `manifest.entry.path` (`index.js`) and verifies its SHA-256 against `manifest.entry.sha256`.
5. Instantiates `BookSource` inside QuickJS.

→ Next: [05. QuickJS Runtime & Polyfills](05-QuickJS-Runtime-and-Polyfills)
