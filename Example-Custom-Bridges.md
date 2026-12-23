# Custom OkHttp & Bridges

## Custom `OkHttpClient` (Proxies, Timeouts, Logging)

```kotlin
val customClient = BookKit.defaultOkHttpClient().newBuilder()
    .connectTimeout(15, TimeUnit.SECONDS)
    .readTimeout(30, TimeUnit.SECONDS)
    .build()

val kit = BookKit(
    BookKitConfig(
        okHttpClient = customClient,
    )
)
```

## Custom `FetchBridge` (Testing or Custom Networking)

```kotlin
val kit = BookKit(
    BookKitConfig(
        fetchBridge = FetchBridge { url, headers, method, body, options ->
            // Custom HTTP stack or fixture mock
            FetchV2Response(
                status = 200,
                ok = true,
                headers = mapOf("content-type" to "text/html"),
                finalUrl = url,
                body = "<html>...</html>",
                bodyDropped = false,
                dropReason = null,
                bodyBytes = 19,
                bodyMagicHex = "",
                contentType = "text/html",
                error = null,
                durationMs = 1L,
            )
        }
    )
)
```
