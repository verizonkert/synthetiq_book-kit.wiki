# BookSource

Package: `dev.synthetiq.bookkit.runtime`

Implements `java.io.Closeable`.

## Properties

- `val manifest: ModuleManifest`
- `val id: String`
- `val name: String`
- `val contentType: ContentType`
- `val language: String`
- `val capabilities: List<String>`

## Methods

| Method | Signature |
| --- | --- |
| `search` | `suspend fun search(query: String, page: Int = 1): SearchResult` |
| `getDetails` | `suspend fun getDetails(id: String): MediaDetails` |
| `getChapters` | `suspend fun getChapters(id: String): List<Chapter>` |
| `getImages` | `suspend fun getImages(chapterId: String): List<PageImage>` |
| `getText` | `suspend fun getText(sectionId: String): TextContent` |
| `getResources` | `suspend fun getResources(itemId: String): List<PublicationResource>` |
| `getAudio` | `suspend fun getAudio(chapterId: String): List<AudioTrack>` |
| `getDiscoveryHome` | `suspend fun getDiscoveryHome(): DiscoveryHome` |
| `getDiscoveryFeed` | `suspend fun getDiscoveryFeed(feedId: String, page: Int = 1): SearchResult` |
| `getFilters` | `suspend fun getFilters(): JsonElement` |
| `callRaw` | `suspend fun callRaw(handlerName: String, args: List<JsonElement> = emptyList()): JsonElement` |
| `close` | `override fun close()` |
