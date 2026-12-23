# 01. Introduction

**synthetiq-book-kit** (`dev.synthetiq.bookkit`) is a lightweight Android Kotlin library that dynamically loads and executes JavaScript source modules from [Synthetiq-HQ/synthetiq-manga-sources](https://github.com/Synthetiq-HQ/synthetiq-manga-sources)—the module repository built for the iOS app [Synthetiq Books](https://apps.apple.com/us/app/synthetiq-books/id6792601257)—inside any Android app using QuickJS, without bundling any scraped site code.

## Terminology: Extensions = Modules

In `synthetiq-book-kit` and [Synthetiq-HQ/synthetiq-manga-sources](https://github.com/Synthetiq-HQ/synthetiq-manga-sources), **extensions are referred to as modules** (e.g., `ModuleManifest`, `ModuleLimits`, `globalThis.SynthetiqModule`, and `modules/<slug>/`). Whenever this documentation says **module** (or **source**), it means the equivalent of an extension in Mihon/Tachiyomi-style ecosystems.

## Why BookKit?

- **Zero bundled sources**: The library contains only the runtime engine. Source modules are fetched dynamically at runtime from any compatible GitHub/HTTP(S) repository or local directory.
- **All 4 Content Types**:
  - `ContentType.PAGE_IMAGES` (`pageImages`) — Manga, manhwa, manhua, and comics
  - `ContentType.TEXT` (`text`) — Web novels and light novels
  - `ContentType.PUBLICATION` (`publication`) — EPUB and PDF downloads
  - `ContentType.AUDIO` (`audio`) — Audiobooks
- **Isolated QuickJS Execution**: Runs JavaScript modules in-process via `io.github.dokar3:quickjs-kt` with Kotlin Coroutines, without needing a headless `WebView` for standard HTTP modules.
- **Strict Policy & Integrity**: Enforces SHA-256 verification, `allowedHosts` wildcards, script size limits, response byte limits, concurrency semaphores, and handler timeouts.

## Relationship to `synthetiq-manga-sources`

`Synthetiq-HQ/synthetiq-manga-sources` has no open-source license, so `synthetiq-book-kit` (licensed under **Apache 2.0**) does **not** vendor or redistribute any module files. Instead, your app points `BookKit` at a repository URL (such as `https://raw.githubusercontent.com/Synthetiq-HQ/synthetiq-manga-sources/main`) and loads modules dynamically at runtime.

→ Next: [02. Architecture](02-Architecture)
