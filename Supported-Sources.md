# Supported Sources

All modules are loaded dynamically at runtime from the official source repository:

- **Synthetiq Organization**: [Synthetiq · GitHub](https://github.com/Synthetiq-HQ)
- **Synthetiq Website**: [synthetiq.uk](https://synthetiq.uk/)
- **Official iOS App**: [Synthetiq Books — App Store](https://apps.apple.com/us/app/synthetiq-books/id6792601257)
- **GitHub Repository**: [Synthetiq-HQ/synthetiq-manga-sources](https://github.com/Synthetiq-HQ/synthetiq-manga-sources)
- **Default `repoUrl` in `BookKit`**: `https://raw.githubusercontent.com/Synthetiq-HQ/synthetiq-manga-sources/main`
- **Source Invite Link**: [Invites — Synthetiq](https://synthetiq.uk/invite/books)

> **Note:** In this ecosystem, extensions are referred to as **modules** (`modules/<slug>/manifest.json` + `index.js`).

The repository currently contains **48** modules across 4 content types (`37` `pageImages`, `4` `text`, `4` `audio`, `3` `publication`).

---

## Manga / Comics (`pageImages`)

| Name | ID | Language | Status | `BookKit` / Live Notes |
| --- | --- | --- | --- | --- |
| SynManga (English only) | `synthetiq-manga-v1` | `en` | `active` | Verified in `BookKit` |
| WeebCentral | `weebcentral-v2` | `en` | `active` | Verified in `BookKit` |
| Internet Archive Scans | `internet-archive` | `multi` | `active` | Verified in `BookKit` |
| MangaKatana | `mangakatana` | `en` | `active` | Verified in `BookKit` |
| Black Clover Online | `black-clover` | `en` | `active` | Verified in `BookKit` |
| The Beginning After The End | `beginning-after-the-end` | `en` | `active` | Verified in `BookKit` |
| Solo Leveling | `solo-leveling` | `en` | `active` | Verified in `BookKit` |
| Haikyuu | `haikyuu` | `en` | `active` | Verified in `BookKit` |
| SNAFU Comics | `snafu` | `en` | `active` | Verified in `BookKit` |
| Grabber Zone | `grabber-zone` | `en` | `active` | Verified in `BookKit` |
| xkcd | `xkcd` | `en` | `active` | Verified in `BookKit` |
| Dragon Ball Multiverse | `dbmultiverse` | `en` | `active` | Verified in `BookKit` |
| Comic Fury | `comicfury` | `en` | `active` | Verified in `BookKit` |
| YSK Comics | `yskcomics` | `en` | `active` | Verified in `BookKit` |
| Attack on Titan | `attack-on-titan` | `en` | `active` | Verified in `BookKit` |
| Asura Scans | `asura-scans` | `en` | `active` | Verified in `BookKit` |
| Ichi the Witch | `ichi-the-witch` | `en` | `active` | Verified in `BookKit` |
| One Punch Man | `one-punch-man` | `en` | `active` | Verified in `BookKit` |
| Kingdom | `kingdom` | `en` | `active` | Verified in `BookKit` |
| Inkora | `inkora` | `en` | `active` | Verified in `BookKit` |
| MangaFire | `mangafire-v2` | `en` | `active` | Requires host `WebView` `PageBridge` (`pagev2`) |
| ColorizedManga (Aliclat) | `colorizedmanga` | `en` | `active` | Live probe passed (certain titles return HTTP 451 upstream) |
| MangaDex (Español) | `mangadex-es` | `es` | `active` | Live probe passed (upstream may redirect/rate-limit) |
| Synthetiq Manga | `books-owned-pi-qa-v1` | `multi` | `active` | Requires Synthetiq device grant |
| Atsu | `atsu` | `en` | `active` | Upstream HTTP 403 |
| MGRead (LikeManga) | `mgread` | `en` | `active` | Upstream HTTP 403 |
| Comic Growl | `comicgrowl` | `ja` | `active` | Upstream HTTP 403 |
| Kagurabachi | `kagurabachi` | `en` | `active` | Upstream timeout |
| MangaWorld | `mangaworld` | `it` | `active` | Upstream `discoveryHome` empty |
| One Piece Manga Online | `onepiece-manga-online` | `en` | `active` | Upstream no owned chapter links |
| Sakamoto Days | `sakamoto-days` | `en` | `active` | Upstream redirected to unsupported host |
| Blue Lock | `blue-lock` | `en` | `active` | Upstream terminated |
| Chikari | `chikari` | `en` | `active` | Upstream unsupported image host |
| Gachiakuta | `gachiakuta` | `en` | `retired` | Retired |
| Weeb Central (Retired) | `weeb-central` | `en` | `retired` | Retired (use `weebcentral-v2`) |
| Poseidon Scans (Retired) | `poseidon-scans` | `fr` | `retired` | Retired |
| MangaBall (Retired) | `mangaball` | `multi` | `retired` | Retired |

---

## Novels (`text`)

| Name | ID | Language | Status | Notes |
| --- | --- | --- | --- | --- |
| Lnori | `lnori` | `en` | `active` | Verified working in live probe |
| NovelFire | `novelfire` | `en` | `active` | Upstream HTTP 522 |
| NovelNeko Web-Novels | `novelneko-web` | `fr` | `active` | Upstream fetch failed |
| NovelFrance (Retired) | `novelfrance` | `fr` | `retired` | Retired |

---

## Publications (`publication`)

| Name | ID | Language | Status | Notes |
| --- | --- | --- | --- | --- |
| Internet Archive Publications | `internet-archive-publications` | `multi` | `active` | Verified working in live probe |
| OceanofPDF | `oceanofpdf` | `multi` | `active` | Requires host `WebView` `PageBridge` (`pagev2`) |
| NovelNeko Light-Novels | `novelneko-light` | `fr` | `active` | Upstream fetch failed |

---

## Audiobooks (`audio`)

| Name | ID | Language | Status | Notes |
| --- | --- | --- | --- | --- |
| LibriVox Audiobooks | `librivox` | `multi` | `active` | Verified working in live probe |
| Golden Audiobooks | `goldenaudiobooks` | `en` | `active` | Verified working in live probe |
| Hot Audiobooks | `hot-audiobooks` | `en` | `active` | Verified working in live probe |
| AudioAZ (Prototype) | `audioaz` | `multi` | `active` | Verified working in live probe |
