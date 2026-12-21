# PlayBare

**Bare minimum setup. Pure cinema.**

A modern, fast, cinema-first streaming app for **Android TV, Google TV, Amazon Fire TV, and macOS**.

## Download

- **Web Download Page:** [https://ridhgrg-dev.github.io/playbare/](https://ridhgrg-dev.github.io/playbare/)
- **Fire TV / Android TV APK:** [Download PlayBare TV APK](https://github.com/ridhgrg-dev/playbare/releases/latest/download/playbare-tv.apk)
- **macOS (Apple Silicon — M1–M4):** [Download PlayBare-macOS-AppleSilicon.dmg](https://github.com/ridhgrg-dev/playbare/releases/latest/download/PlayBare-macOS-AppleSilicon.dmg)
- **macOS (Intel MacBook):** [Download PlayBare-macOS-Intel.dmg](https://github.com/ridhgrg-dev/playbare/releases/latest/download/PlayBare-macOS-Intel.dmg)
- **All Releases:** [GitHub Releases](https://github.com/ridhgrg-dev/playbare/releases)

## Install on Fire TV / Android TV

1. Install **Downloader** by AFTVnews on your Fire TV or Android TV.
2. Enable **Install Unknown Apps** for Downloader in device settings.
3. Open Downloader and enter:
   `https://ridhgrg-dev.github.io/playbare/`
4. Click **Download APK** and install.
5. Future updates can be installed directly inside the app under **Settings → Updates**.

## Install on macOS

1. Download the `.dmg` for your Mac (**Apple Silicon** or **Intel**), open it, and drag **PlayBare.app** into **Applications**.
2. If macOS displays an unidentified developer notice, run this one-time Terminal command:
   ```bash
   xattr -cr /Applications/PlayBare.app && open -a PlayBare
   ```
3. Already set up on Fire TV? Open **Settings → Import from Fire TV** to copy AllDebrid, Trakt, and preferences in one click.

## Highlights

- **Obsidian Cinema Interface** — Clean upper-right hero spotlight framing, smooth scroll-aware dimming, ClearLogos, and silky 60fps navigation across TV and Mac.
- **Borderless Cinema Player** — Edge-to-edge HUD with crisp timeline scrubbing, 1-click **Skip Intro & Recap**, **Audio Boost (+6/+12 dB)**, online **OpenSubtitles v3** with cinema styles, visual **Up Next** & in-player **Episodes** drawer, and bundled FFmpeg MKV remuxing / IINA & VLC handoff on macOS.
- **Zero-Config Library** — Instant Movies & Shows discovery with **Continue Watching**, **My List**, and full 2-way **Trakt** sync.
- **30-Second Phone & Cross-Device Setup** — Scan the on-screen QR code to connect Debrid services, search from your phone, or sync settings across Fire TV and macOS.

> **Note:** This repository hosts public releases and documentation only. PlayBare is proprietary closed-source software.
