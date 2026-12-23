# Browse & Search

## Discovery Home + Fallback Search

Some modules implement `discoveryHome()` (e.g., Popular / Latest), while single-series or search-only modules may return empty sections. A common pattern (used in `:sample`):

```kotlin
val source = kit.loadSource(entry.id)

var sections = runCatching { source.getDiscoveryHome().sections }
    .getOrDefault(emptyList())
    .filter { it.items.isNotEmpty() }

if (sections.isEmpty()) {
    val fallback = runCatching { source.search("a", page = 1).items }
        .getOrDefault(emptyList())
    if (fallback.isNotEmpty()) {
        sections = listOf(DiscoverySection(id = "browse", title = "Browse", items = fallback))
    }
}
```

## Multi-Source Parallel Search

```kotlin
val results = kit.searchAll(
    query = "one piece",
    sourceIds = listOf("weebcentral-v2", "mangakatana", "asura-scans"),
    page = 1,
)

for (entry in results) {
    if (entry.result != null) {
        println("${entry.sourceName}: ${entry.result.items.size} matches")
    } else {
        println("${entry.sourceName} failed: ${entry.error?.message}")
    }
}
```
