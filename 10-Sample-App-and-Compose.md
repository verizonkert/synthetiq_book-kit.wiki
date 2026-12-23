# 10. Sample App & Compose Integration

The `:sample` module (`dev.synthetiq.bookkit.sample`) demonstrates how to integrate `book-kit` in a Jetpack Compose + `ViewModel` Android app.

## Key Screens

1. **Catalog Screen**: Displays active sources from `BookKit.getCatalog(CatalogFilter(status = "active"))` with `ContentType` filter chips (`All`, `PAGE_IMAGES`, `TEXT`, `PUBLICATION`, `AUDIO`) and source icons.
2. **Source Browser**: Calls `source.getDiscoveryHome()` on open, falling back to `source.search("a", 1)` if a module has no discovery sections, plus a search bar with IME `Search` support.
3. **Details & Chapters Screen**: Displays cover art, authors, status, description, and either the chapter list or a **View Publication Downloads** button for `ContentType.PUBLICATION`.
4. **Reader Screen**: Renders `PAGE_IMAGES` via Coil `AsyncImage`, `TEXT` in a scrollable reader, and `PUBLICATION` / `AUDIO` resource links.

## Coil `ImageLoader` Setup

In `MainActivity.onCreate`, Coil is configured with `BookKit.defaultOkHttpClient()` (for DoH DNS fallback) plus a mobile Chrome `User-Agent` interceptor and per-request `Referer` headers from `manifest.baseURL` and `page.headers`:

```kotlin
val imageClient = BookKit.defaultOkHttpClient().newBuilder()
    .addInterceptor { chain ->
        val req = chain.request()
        val builder = req.newBuilder()
        if (req.header("User-Agent") == null) {
            builder.header("User-Agent", MOBILE_CHROME_UA)
        }
        chain.proceed(builder.build())
    }
    .build()

Coil.setImageLoader(
    ImageLoader.Builder(applicationContext)
        .okHttpClient(imageClient)
        .build()
)
```

→ Next: [11. Security & Limitations](11-Security-and-Limitations)
