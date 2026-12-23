# Details & Reader

## Loading Details & Chapters

```kotlin
val details = source.getDetails(item.id)
val chapters = if (source.contentType == ContentType.PUBLICATION) {
    emptyList()
} else {
    source.getChapters(details.id)
}
```

## Handling All 4 Content Types

```kotlin
when (source.contentType) {
    ContentType.PAGE_IMAGES -> {
        val pages = source.getImages(chapter.id)
        // Pass page.url and page.headers (e.g. Referer) to Coil / Glide
    }
    ContentType.TEXT -> {
        val text = source.getText(chapter.id)
        // Render text.html or text.content
    }
    ContentType.PUBLICATION -> {
        val resources = source.getResources(details.id)
        // Download resource.url (EPUB / PDF) with resource.headers
    }
    ContentType.AUDIO -> {
        val tracks = source.getAudio(chapter.id)
        // Stream track.url in ExoPlayer / Media3 with track.headers
    }
}
```
