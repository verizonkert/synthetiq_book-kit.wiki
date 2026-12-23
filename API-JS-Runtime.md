# JS Runtime & Polyfills

`JsPolyfills.SCRIPT` initializes the following globals inside QuickJS before evaluating a module's `index.js`:

- **`console`**: `log`, `info`, `warn`, `error`, `debug`
- **`URL(input, base?)`**: Parses `protocol`, `host`, `hostname`, `port`, `origin`, `pathname`, `search`, `hash`, `href`, and `searchParams`
- **`URLSearchParams(init?)`**: `append`, `set`, `get`, `getAll`, `has`, `delete`, `entries`, `keys`, `values`, `forEach`, `toString`, `Symbol.iterator`
- **`TextEncoder`** / **`TextDecoder`**: UTF-8 byte array encoding/decoding
- **`btoa`** / **`atob`**: Base64 encoding/decoding
- **`fetchv2(url, headers, method, body, options)`**: Async wrapper around `__nativeFetchV2` returning a response object with `.text()` and `.json()`
- **`pagev2(task)`**: Async wrapper around `__nativePageV2`
- **`reportProgress(payload)`**: Async wrapper around `__nativeReportProgress`
