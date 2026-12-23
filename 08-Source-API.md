# 08. Source API (`BookSource`)

Every loaded module is exposed as a `BookSource` with normalized `suspend` methods matching the `synthetiq-manga-sources` JavaScript contract.

## Discovery & Search

| Method | JS Handler | Return Type |
| --- | --- | --- |
| `getDiscoveryHome()` | `discoveryHome()` | `DiscoveryHome` (`sections: List<DiscoverySection>`) |
| `getDiscoveryFeed(feedId, page = 1)` | `discoveryFeed(feedId, page)` | `SearchResult` |
| `search(query, page = 1)` | `searchResults(query, page)` | `SearchResult` (`items`, `hasMore`) |
| `getFilters()` | `getFilters()` | `JsonElement` |

## Metadata & Chapters

| Method | JS Handler | Return Type |
| --- | --- | --- |
| `getDetails(id)` | `extractDetails(id)` | `MediaDetails` |
| `getChapters(id)` | `extractChapters(id)` | `List<Chapter>` |

## Terminal Extractors (by `ContentType`)

| `ContentType` | Method | JS Handler | Return Type |
| --- | --- | --- | --- |
| `PAGE_IMAGES` | `getImages(chapterId)` | `extractImages(chapterId)` | `List<PageImage>` |
| `TEXT` | `getText(sectionId)` | `extractText(sectionId)` | `TextContent` |
| `PUBLICATION` | `getResources(itemId)` | `extractResources(itemId)` | `List<PublicationResource>` |
| `AUDIO` | `getAudio(chapterId)` | `extractAudio(chapterId)` | `List<AudioTrack>` |

## Raw Handler Escape Hatch

If a module exposes custom or experimental handlers, you can call them directly:

```kotlin
val raw: JsonElement = source.callRaw("customHandler", listOf(JsonPrimitive("arg1")))
```

If the handler is not exported by the module, `BookSource` throws `BookKitException(ErrorCode.UNSUPPORTED_HANDLER)`.

→ Next: [09. Data Models & Types](09-Data-Models-and-Types)
