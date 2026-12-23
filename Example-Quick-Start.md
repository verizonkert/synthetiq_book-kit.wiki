# Quick Start

```kotlin
import dev.synthetiq.bookkit.BookKit
import dev.synthetiq.bookkit.BookKitConfig
import dev.synthetiq.bookkit.model.CatalogFilter
import dev.synthetiq.bookkit.model.ContentType

suspend fun loadWeebCentral() {
    val kit = BookKit(
        BookKitConfig(
            verifyHashes = true,
        )
    )

    kit.use {
        // 1. Browse active English manga sources
        val sources = it.getCatalog(
            CatalogFilter(
                contentTypes = setOf(ContentType.PAGE_IMAGES),
                language = "en",
                status = "active",
            )
        )
        println("Available: ${sources.map { s -> s.name }}")

        // 2. Load a source
        val wc = it.loadSource("weebcentral-v2")

        // 3. Search, fetch details, chapters, and pages
        val search = wc.search("chainsaw man", page = 1)
        val details = wc.getDetails(search.items.first().id)
        val chapters = wc.getChapters(details.id)
        val pages = wc.getImages(chapters.first().id)

        println("${details.title}: ${chapters.size} chapters, ${pages.size} pages in first")
    }
}
```
