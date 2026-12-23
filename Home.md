# Synthetiq BookKit Wiki

Welcome to the official documentation for **synthetiq-book-kit** (`dev.synthetiq.bookkit`), a lightweight Android Kotlin SDK—inspired by `mihon-kit`—to dynamically load and run [Synthetiq-HQ/synthetiq-manga-sources](https://github.com/Synthetiq-HQ/synthetiq-manga-sources) JavaScript modules inside any Android application using **QuickJS** and **OkHttp**.

- **Repository**: [verizonkert/synthetiq_book-kit](https://github.com/verizonkert/synthetiq_book-kit)
- **License**: Apache License 2.0
- **Source Catalog**: [Synthetiq-HQ/synthetiq-manga-sources](https://github.com/Synthetiq-HQ/synthetiq-manga-sources) ([Invites — Synthetiq](https://synthetiq.uk/invite/books))
- **Synthetiq**: [Synthetiq · GitHub](https://github.com/Synthetiq-HQ) · [synthetiq.uk](https://synthetiq.uk/) · [Synthetiq Books (iOS App Store)](https://apps.apple.com/us/app/synthetiq-books/id6792601257)

> **Terminology Note:** In the Synthetiq ecosystem and `synthetiq-book-kit`, what other readers call an **"extension"** is referred to as a **"module"** (`ModuleManifest`, `SynthetiqModule`, `modules/<slug>/`).

---

## Core Guides

| Section | Description |
| --- | --- |
| [01. Introduction](01-Introduction) | Overview, supported content types, and design goals |
| [02. Architecture](02-Architecture) | How `BookKit`, `RepoLoader`, `BookSource`, QuickJS, and OkHttp fit together |
| [03. Installation & Setup](03-Installation-and-Setup) | JitPack / Gradle setup, Android permissions, and ProGuard rules |
| [04. Repository & Catalog System](04-Repository-and-Catalog-System) | Fetching, filtering, and verifying `index.json` and `manifest.json` |
| [05. QuickJS Runtime & Polyfills](05-QuickJS-Runtime-and-Polyfills) | Embedded JS execution, `JsPolyfills`, and UTF-8 handling |
| [06. Host Bridges (fetchv2 & pagev2)](06-Host-Bridges) | `OkHttpFetchBridge`, `FallbackDohDns`, and `GuardedPageBridge` |
| [07. Source Management (BookKit)](07-Source-Management) | Caching, unloading, multi-source `searchAll`, and lifecycle |
| [08. Source API (BookSource)](08-Source-API) | `search`, `getDetails`, `getChapters`, `getImages`, `getText`, `getResources`, `getAudio` |
| [09. Data Models & Types](09-Data-Models-and-Types) | Strongly typed Kotlin data classes and `ResultNormalizers` |
| [10. Sample App & Compose Integration](10-Sample-App-and-Compose) | Walkthrough of the `:sample` Jetpack Compose app and Coil setup |
| [11. Security & Limitations](11-Security-and-Limitations) | SHA-256 verification, `allowedHosts`, timeouts, and known limits |
| [12. Development & Testing](12-Development-and-Testing) | Building AAR/APK, unit tests, and live compatibility tests |

---

## Quick Links

- **New to BookKit?** Start with [Installation & Setup](03-Installation-and-Setup) and [Quick Start](Example-Quick-Start).
- **Looking for class signatures?** See the [API Reference](API-Reference).
- **Checking source compatibility?** See [Supported Sources](Supported-Sources).
