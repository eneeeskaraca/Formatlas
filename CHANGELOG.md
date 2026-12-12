# Changelog

All notable changes to Formatlas are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Windows GitHub Actions CI workflow running Ruff linting, the Python `pytest` suite with FFmpeg, and C# installer maintenance tests.
- Community and governance documentation (`CHANGELOG.md`, `CONTRIBUTING.md`, `SECURITY.md`, and GitHub issue templates).
- Expanded `THIRD_PARTY_NOTICES.txt` covering `caj2pdf` and all direct Python and native dependencies.
- README hero screenshot, animated walkthrough GIF, SmartScreen note, and download usage notice.

## [0.47.1] - 2026-12-12

### Added
- **Initial public open-source MVP release** of Formatlas under the MIT License.
- **Images:** Batch conversion (HEIC, Camera RAW, PNG, WebP, AVIF, BMP, TIFF, GIF, TGA, ICO, PNG-to-SVG), quality & KiB size cap, resize/rotate/flip, live before/after enhancement, animated GIF preservation, 7-size ICO generation, `.fmtqueue` plans, and parallel jobs.
- **Video & Audio:** Bundled FFmpeg conversion, trim/fast-trim, split, join, mix, mux, frame extraction, slideshow builder, stem separation, reverse, effects, subtitles, metadata tags, cover art, BIK/MIDI support, hardware acceleration, and two-pass size limits.
- **PDF & Documents:** Merge, split, images-to-PDF, lossless compression, AES-256 encryption, page rendering, embedded JPEG extraction, Word/Excel/HTML/TXT/Markdown conversion, CAJ/KDH conversion, and optional Calibre e-book conversion.
- **Archive:** Batch extract ZIP, RAR, and 7z (with password support); create ZIP and 7z archives.
- **Utilities:** Conversion Recipes with File Explorer right-click integration, global `Ctrl+V` Clipboard Image crop & export, Logo Pack generator, lossless Clean Metadata, built-in local Player, Screen Recording, Web Video Download (`yt-dlp`), Rip Disc (DVD/Blu-ray/Audio CD), Batch Rename with undo, and Windows Text to Speech.
- **Interface & Updates:** Live Turkish and English language switching without restart, Light and AMOLED Dark themes, system tray & startup options, and SHA-256 verified `.msi` in-app updates with automatic relaunch after closing to update.
