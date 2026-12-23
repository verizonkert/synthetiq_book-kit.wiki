# Supported Sources

`synthetiq-book-kit` supports all 4 content types from [Synthetiq-HQ/synthetiq-manga-sources](https://github.com/Synthetiq-HQ/synthetiq-manga-sources) (**48** total modules: 37 `pageImages`, 4 `text`, 4 `audio`, 3 `publication`).

## Verified Working in `BookKit` QuickJS Runtime (Manga)

The following **20** manga (`pageImages`) modules were verified end-to-end (`search`/`discovery` → `details` → `chapters` → `images`) inside `BookKit`'s Kotlin/QuickJS runtime (`LiveKitCompatTest`):

- `synthetiq-manga-v1` (SynManga)
- `weebcentral-v2` (WeebCentral)
- `internet-archive` (Internet Archive Scans)
- `mangakatana` (MangaKatana)
- `black-clover` (Black Clover Online)
- `beginning-after-the-end` (TBATE)
- `solo-leveling` (Solo Leveling)
- `haikyuu` (Haikyuu)
- `snafu` (SNAFU Comics)
- `grabber-zone` (Grabber Zone)
- `xkcd` (xkcd)
- `dbmultiverse` (Dragon Ball Multiverse)
- `comicfury` (Comic Fury)
- `yskcomics` (YSK Comics)
- `attack-on-titan` (Attack on Titan)
- `asura-scans` (Asura Scans)
- `ichi-the-witch` (Ichi the Witch)
- `one-punch-man` (One Punch Man)
- `kingdom` (Kingdom)
- `inkora` (Inkora)

## Other Content Types (Verified in Live Probe)

- **Audio (`audio`)**: `librivox`, `goldenaudiobooks`, `hot-audiobooks`, `audioaz`
- **Text (`text`)**: `lnori`
- **Publication (`publication`)**: `internet-archive-publications`

## Requires Host `WebView` `PageBridge` (`pagev2`)

- `mangafire-v2` (`pageImages`)
- `oceanofpdf` (`publication`)
