<div align="center">

<img src="docs/assets/logo.png" width="128" alt="Cutiepy logo">

# Cutiepy

**An open music player for Android phones and Android TV.**

A fluid Jetpack Compose interface with Liquid Glass styling, gapless playback engine,
studio-grade 10-band EQ & audio pipeline, word-synced lyrics, and sandboxed extension support.

[![Download Latest Release](https://img.shields.io/badge/Download-Latest%20Release-1ED760?style=for-the-badge&logo=android&logoColor=black)](https://github.com/muuushfique/cutiepy/releases/latest)

![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue)
![Android 8+](https://img.shields.io/badge/Android-8%2B-3ddc84?logo=android&logoColor=white)
![Android TV](https://img.shields.io/badge/Android%20TV-supported-3ddc84?logo=androidtv&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.3-7f52ff?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285f4?logo=jetpackcompose&logoColor=white)
![Media3](https://img.shields.io/badge/Media3-ExoPlayer-ff6f00)

[Download](#download) ·
[Features](#features) ·
[Extensions](#extensions) ·
[Building](#building-from-source) ·
[License & Attribution](#license--attribution)

</div>

---

## Download

Grab the latest **Cutiepy** APKs directly from **[GitHub Releases](https://github.com/muuushfique/cutiepy/releases/latest)** (with `SHA256SUMS.txt` verification):

| File | Devices |
| --- | --- |
| **`Cutiepy-Android-arm64.apk`** *(Recommended)* | Modern 64-bit Android phones (`arm64-v8a`, Android 8.0+) |
| **`Cutiepy-Android-arm32.apk`** | Older or 32-bit Android phones (`armeabi-v7a`) |
| **`Cutiepy-TV-arm64.apk`** | 64-bit Android TV & Google TV devices |
| **`Cutiepy-TV-arm32.apk`** | 32-bit streaming sticks & smart TVs |

---

## Features

### Playback & Audio
- **Instant starts & gapless crossfade** — standby playback engine keeps skips and transitions seamless.
- **Offline-first library** — Home, Your Library, Liked Songs, and saved playlists remain browsable offline.
- **Hi-Res / Lossless verification** — inspects FLAC streams during playback and surfaces verified quality badges.
- **Studio audio pipeline** — 10-band equalizer with per-device presets, loudness levelling, speed/pitch controls, reverb, compressor, stereo width, and peak limiter.
- **Power queue controls** — smart shuffle with artist spacing, drag-to-reorder queue, sleep timer with fade-out, and repeat modes.

### Interface & Lyrics
- **Liquid Glass & customizable themes** — multiple interface styles including Liquid Glass refraction, AMOLED black, cover-tinted Home glow, and selectable launcher icons.
- **Word-synced lyrics** — full-screen animated cover-colored backdrop with depth-of-field styling and optional lock-screen lyrics glow.
- **Cutiepy TV & Wear OS** — companion Android TV experience with local network phone pairing and remote control.

---

## Extensions

Cutiepy is an open music player framework that hosts independently developed plugins in an isolated sandbox (`.sxt` bundles, AIDL plugin apps, and Orpheon extensions). Users choose which extensions to install and in what priority order under **Settings → Extensions**. Cutiepy does not bundle any third-party content extension in its source.

---

## Building from Source

```bash
cd android
./gradlew :app:assembleMobileRelease :app:assembleTvRelease
```

---

## License & Attribution

Cutiepy is a rebranded fork of **[Spotishit](https://github.com/obeliskbots/spotishit)** and is distributed under the **GNU Affero General Public License v3.0** ([LICENSE](LICENSE)). Full upstream credits, licenses, and notices are preserved in [NOTICE.md](NOTICE.md).
