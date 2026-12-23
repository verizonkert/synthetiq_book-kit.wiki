# 09. Data Models & Types

JavaScript modules in `synthetiq-manga-sources` sometimes return slightly different field names (e.g., `cover` vs `image` vs `poster`, `author` vs `authors`, `synopsis` vs `description`, or `chapters` vs an array). `ResultNormalizers` maps all variants into consistent Kotlin data classes while preserving the original `JsonObject` in `.raw`.

## Normalized Media Models

- **`MediaItem`**: `id`, `title`, `url`, `image`, `subtitle`, `language`, `raw: JsonObject`
- **`SearchResult`**: `items: List<MediaItem>`, `hasMore: Boolean`
- **`MediaDetails`**: `id`, `title`, `altTitles`, `description`, `cover`, `status`, `authors`, `artists`, `genres`, `tags`, `language`, `url`, `raw: JsonObject`
- **`Chapter`**: `id`, `title`, `number: Double?`, `volume: Double?`, `releaseDate`, `language`, `url`, `locked: Boolean?`, `raw: JsonObject`
- **`PageImage`**: `url`, `index: Int`, `headers: Map<String, String>`, `scrambleOffset: Int?` (automatically parses `#scrambled_<N>` suffixes)
- **`TextContent`**: `content: String`, `html: String?`, `title: String?`
- **`PublicationResource`**: `format` (`"epub"` / `"pdf"`), `url`, `fileName`, `size: Long?`, `headers`, `raw: JsonObject`
- **`AudioTrack`**: `url`, `title`, `duration: Double?`, `format`, `headers`
- **`DiscoveryHome` / `DiscoverySection`**: `sections: List<DiscoverySection>` (`id`, `title`, `items`)

→ Next: [10. Sample App & Compose Integration](10-Sample-App-and-Compose)
