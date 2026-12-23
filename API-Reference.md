# API Reference

Package: `dev.synthetiq.bookkit`

## Core Classes

- [BookKit & BookKitConfig](API-BookKit) — High-level catalog, source cache, and parallel search manager
- [BookSource](API-BookSource) — Loaded QuickJS module runtime & typed content extractors
- [RepoLoader & LoadOptions](API-RepoLoader) — Low-level `index.json`, `manifest.json`, and `index.js` loader
- [ModuleBridges & FallbackDohDns](API-ModuleBridges) — `OkHttpFetchBridge`, `GuardedPageBridge`, and DoH DNS
- [SecurityPolicy & BookKitException](API-SecurityPolicy) — Host/hash validation and `ErrorCode` reference
- [Data Models Reference](API-Data-Models) — Catalog, Media, and Bridge data classes
- [JS Runtime & Polyfills](API-JS-Runtime) — JavaScript environment and native bindings
