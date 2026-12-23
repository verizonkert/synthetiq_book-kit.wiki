# Data Models Reference

Package: `dev.synthetiq.bookkit.model`

## Catalog Models (`CatalogModels.kt`)

- `ContentType`: `PAGE_IMAGES` (`"pageImages"`), `TEXT` (`"text"`), `PUBLICATION` (`"publication"`), `AUDIO` (`"audio"`)
- `AssetDescriptor(path: String, sha256: String)`
- `CatalogEntry(id, familyID, name, version, language, contentType, contentRating, releaseTrack, status, sortPriority, manifest, icon)`
- `CatalogIndex(schemaVersion, generatedAt, modules: List<CatalogEntry>)`
- `ModuleLimits(cacheTTLSeconds, maxConcurrentRequests, maxResponseBytes, maxScriptBytes, timeoutMilliseconds)`
- `ModuleManifest(contractVersion, id, familyID, name, version, minimumAppVersion, language, contentType, contentRating, releaseTrack, status, isFlagship, legacyIDs, baseURL, universalLink, capabilities, allowedHosts, entry, icon, limits, attribution)`
- `CatalogFilter(contentTypes, language, status, releaseTrack, contentRating)`

## Media Models (`MediaModels.kt`)

- `MediaItem`, `SearchResult`, `MediaDetails`, `Chapter`, `PageImage`, `TextContent`, `PublicationResource`, `AudioTrack`, `DiscoverySection`, `DiscoveryHome`, `SourceSearchResult`

## Bridge Models (`BridgeModels.kt`)

- `FetchV2Options(followRedirects, maxBytesHint, responseClass, timeoutMilliseconds, implicitCookies)`
- `FetchV2Response(status, ok, headers, finalUrl, body, bodyDropped, dropReason, bodyBytes, bodyMagicHex, contentType, error, durationMs)`
- `FetchBridge` (`fun interface`)
- `PageV2Task(url, headers, timeoutMilliseconds, settleMilliseconds, includeHTML, captureResponseBodies, maxEntries, maxResponseCharacters, actionScript, returnScript, waitForSelector, waitForURLIncludes, waitForRequestURLIncludes, waitForResponseURLIncludes, waitForResponseBodyIncludes)`
- `PageV2Event(phase, url, status, body)`
- `PageV2Result(finalURL, title, html, cookies, events, evaluatedData)`
- `PageBridge` (`fun interface`)
- `ProgressCallback` (`fun interface`)
