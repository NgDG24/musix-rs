<div align="center">

# Musix-RS

**Ultra-lightweight, zero-infrastructure desktop music player written in pure Rust.**  
Spotify-inspired library & discovery · Overglow-inspired Cinema Mode · Powered by YouTube Music.

[![Platform](https://img.shields.io/badge/Platform-Windows%20x64%20%7C%20macOS%20(M1--M4%20%26%20Intel)-0078D6?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/NgDG24/musix-rs/releases/latest)
[![Built With](https://img.shields.io/badge/Built%20With-Rust-DEA584?style=for-the-badge&logo=rust&logoColor=black)](#architecture--performance)
[![Latest Release](https://img.shields.io/github/v/release/NgDG24/musix-rs?style=for-the-badge&color=1DB954&label=Download)](https://github.com/NgDG24/musix-rs/releases/latest)
[![License](https://img.shields.io/badge/License-Proprietary%20(Free%20to%20Test)-4B5563?style=for-the-badge)](LICENSE)

[**Download Latest Release (.exe)**](https://github.com/NgDG24/musix-rs/releases/latest) · [**Features**](#-features) · [**Performance**](#-architecture--performance) · [**Quick Start**](#-quick-start) · [**Report an Issue**](https://github.com/NgDG24/musix-rs/issues)

</div>

---

## Overview

**Musix-RS** is a standalone Windows desktop music player engineered from the ground up in **Rust** with one clear goal: deliver a rich, fluid listening experience — complete with synced lyrics, customizable ambient themes, and full-screen Cinema visuals — while consuming a fraction of the RAM used by Electron or WebView-based music apps.

- **Zero Infrastructure**: 100% client-side. No account login, no custom backend servers, no telemetry.
- **No Electron / No WebView / No Browser Engine**: Native software-rendered UI and pure-Rust audio pipeline.
- **Single Portable Executable**: Download `musix-rs.exe` and launch directly — no installer, no console window, no runtime bloat.

---

## Features

### Library & Discovery
- **YouTube Music Integration**: Instant search, daily trending recommendations, curated playlists, and one-click **Similar Songs Radio**.
- **Local Smart Mix ("Cho bạn")**: Personalized recommendations generated 100% locally from your SQLite listening history.
- **Playlists & Queue Management**: Create/delete local playlists, add/remove tracks, enqueue next (`+Q`), Shuffle, Repeat (Off / All / One), and Recently Played history.
- **Offline Audio Cache**: Save tracks for offline playback with an automatic 500 MB LRU local cache.

### Overglow-Inspired Cinema Mode (4 Styles)
Switch smoothly into full-screen **Cinema Mode** with real `cubic-bezier` transitions and 4 visual layouts via the built-in **Style Picker**:
1. **Split Lyrics** — Large album artwork alongside centered, distance-faded synced lyrics.
2. **Spotlight · Clock (`Reflektor`)** — Minimalist stage with a live glowing `HH:MM` clock and word-by-word lyric highlight.
3. **Magazine (`Magazyn`)** — 50/50 editorial split with oversized cover art and italic typography.
4. **Messages (`Wiadomości`)** — Alternating chat-bubble lyrics with an accent-glowing active bubble and upcoming typing indicator (`• • •`).

### Personalization & Audio Engine
- **Theme & Wallpaper Studio**:
  - 7 built-in presets (**Ambient Match** auto-extracted from album art, Spotify Dark, OLED Black, Midnight Purple, Oceanic Cyan, Sunset Amber, Emerald Forest).
  - **Live RGB Color Pickers** for both Background and Accent colors.
  - **Custom Background Image** (PNG / JPG / WEBP / BMP) with adjustable overlay dimness — persisted locally across restarts.
- **Pure-Rust Audio Pipeline**:
  - Built-in **5-Band Stereo Equalizer** (`Flat`, `Bass Boost`, `Vocal`, `Lo-Fi Warm`, `EDM`) + soft-knee RMS loudness normalization.
  - Fixed 512 KB lock-free PCM ring buffer & responsive drag-to-seek bar.
- **Desktop Integration**:
  - **Discord Rich Presence**: Displays current track, artist, cover art, and elapsed time (`Listening to...`) via direct Discord IPC.
  - **Windows SMTC Media Keys**: Full support for keyboard media keys, Bluetooth headphones, and Windows lock-screen controls.
  - **Mini Player & System Tray**: Floating always-on-top compact player and background System Tray mode with automatic working-set memory trimming.
  - **Sleep Timer**: 15m / 30m / 60m countdown or *End of Track* with a smooth 5-second audio fade-out.

---

## Architecture & Performance

| Metric | Typical Electron Player | **Musix-RS** |
| :--- | :---: | :---: |
| **Runtime Engine** | Chromium + Node.js | **Native Rust binary** |
| **RAM (System Tray / Background)** | ~180–350 MB | **~7–12 MB** |
| **RAM (Active UI + Streaming)** | ~350–700 MB | **~15–25 MB** |
| **Audio Buffer Footprint** | Unbounded / Dynamic | **Fixed 512 KB ring buffer** |
| **External Server Required** | Yes | **None (Zero-Infra)** |

---

## Quick Start

### Windows (x64)
1. Go to the [**Releases**](https://github.com/NgDG24/musix-rs/releases/latest) page and download **`musix-rs.exe`**.
2. Double-click **`musix-rs.exe`** to launch directly (no terminal window, no installation required).
   - *Optional*: If Windows SmartScreen displays a prompt for unsigned indie executables, click **More info → Run anyway**.

### macOS (Apple Silicon M1–M4 & Intel)
1. Go to the [**Releases**](https://github.com/NgDG24/musix-rs/releases/latest) page and download:
   - **`Musix-RS-macos-apple-silicon.zip`** (for M1 / M2 / M3 / M4 Macs)
   - **`Musix-RS-macos-intel.zip`** (for Intel Macs)
2. Unzip and drag **`Musix-RS.app`** into your **Applications** folder.
3. Because this is an unsigned indie build, on first launch either **Right-click → Open**, or run once in Terminal:
   ```bash
   xattr -cr /Applications/Musix-RS.app
   ```

### System Requirements
- **Windows**: Windows 10 / 11 (64-bit, `x86_64`)
- **macOS**: macOS 12 Monterey or newer (Apple Silicon & Intel)
- **RAM**: 32 MB free
- **Disk**: ~20 MB (plus automatic rotating SSD stream cache & optional offline cache)

---

## Feedback & Bug Reports

This repository hosts official pre-built binaries for public testing and feedback.  
Found a bug or have a feature request? Open an issue in the [**Issues**](https://github.com/NgDG24/musix-rs/issues) tab!

---

## License

**Proprietary — All Rights Reserved.**  
Musix-RS is **closed-source software** provided free of charge for personal use and testing. Redistribution, reverse engineering, or commercial use without prior written permission from the author is prohibited. See [LICENSE](LICENSE) for full terms.
