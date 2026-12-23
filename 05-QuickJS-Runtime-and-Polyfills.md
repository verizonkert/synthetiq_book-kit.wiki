# 05. QuickJS Runtime & Polyfills

Each loaded module runs in its own isolated `QuickJs` instance (`io.github.dokar3:quickjs-kt`) managed by `BookSource`.

## Script Limits & Concurrency

- **Script Size Limit**: Enforces `manifest.limits.maxScriptBytes` (default `512 KiB`) before evaluating `index.js`, throwing `ErrorCode.SCRIPT_TOO_LARGE` if exceeded.
- **Call Serialization**: `BookSource` protects QuickJS evaluation with a Kotlin `Mutex` (`callMutex`) and enforces `manifest.limits.timeoutMilliseconds` (default `30_000 ms`) using `withTimeout`.

## Built-in JS Polyfills (`JsPolyfills`)

QuickJS is a minimal ES2023 engine without browser/Node globals. `JsPolyfills.SCRIPT` injects:

- `console` (`log`, `info`, `warn`, `error`, `debug`)
- `URL` & `URLSearchParams` (including `.searchParams.set/get/append/delete/toString`, relative URL resolution)
- `TextEncoder` & `TextDecoder` (UTF-8)
- `btoa` & `atob` (Base64)
- `fetchv2(url, headers, method, body, options)` → wired to `__nativeFetchV2`
- `pagev2(task)` → wired to `__nativePageV2`
- `reportProgress(payload)` → wired to `__nativeReportProgress`

## UTF-8 & Promise Handling

- Handler invocations are wrapped in an `async () => { ... }` IIFE that stores the JSON-serialized envelope in `globalThis.__bookkit_out`.
- Non-ASCII characters are escaped as `\uXXXX` in JS before crossing JNI back to Kotlin, preventing multi-byte UTF-8 truncation issues in `quickjs-kt`.

→ Next: [06. Host Bridges (fetchv2 & pagev2)](06-Host-Bridges)
