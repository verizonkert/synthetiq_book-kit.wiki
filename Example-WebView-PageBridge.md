# Interactive `pagev2` (`WebView` `PageBridge`)

Modules that declare `"interactivePage"` (such as `mangafire-v2` and `oceanofpdf`) call `pagev2(task)` to execute inside a real browser context. You can plug in an offscreen Android `WebView` via `BookKitConfig(pageBridge = ...)`:

```kotlin
val kit = BookKit(
    BookKitConfig(
        pageBridge = PageBridge { task ->
            withContext(Dispatchers.Main) {
                // 1. Create or reuse a WebView with JavaScript enabled
                // 2. Load task.url with task.headers
                // 3. Wait for task.waitForSelector / task.settleMilliseconds
                // 4. Run task.actionScript (if non-null)
                // 5. Evaluate task.returnScript via evaluateJavascript()
                // 6. Return PageV2Result(finalURL = ..., html = ..., evaluatedData = ...)
                PageV2Result(
                    finalURL = task.url,
                    html = null,
                    evaluatedData = null,
                )
            }
        }
    )
)
```

> **Note:** Always run `WebView` creation and methods on `Dispatchers.Main`, and return JSON-parsed `JsonElement` values in `evaluatedData`.
