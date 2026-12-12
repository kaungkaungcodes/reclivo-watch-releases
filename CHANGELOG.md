# Changelog

All notable releases of **Reclivo Watch** are documented here.

## [0.1.2] — Pre-Release
- Fix frozen video frame after pausing and returning from Home/background (safely reattach mpv video output `wid`/`vo` on foreground resume while keeping audio/TTS/subtitles in sync).
- Scope Android App Links to `/v/` and `/open` so `https://watch.reclivo.cc` root always opens in the browser while `/open` and `/v/<id>` open Reclivo Watch directly.
- Includes verified `RPATCH01` Delta Patches from both `v0.1.0` and `v0.1.1` (~2.9 MB arm64 / ~3.2 MB armv7 — **~93% saved**).

## [0.1.1] — Pre-Release
- Fix Android App Link deep-link double-routing crash (`_onUnknownRoute` null check) when opening `https://watch.reclivo.cc/v/...` or `reclivowatch://...`.
- Fix split-ABI `versionCode` normalization (`+1000` / `+2000` / `+4000` ABI offsets) in the In-App Updater and Settings build display.
- First `RPATCH01` Delta Patch release (~2.9 MB patch vs ~44 MB full APK — **93.4% saved**).

## [0.1.0] — Pre-Release
- Live Burmese Dubbing (Edge TTS — ကိုသီဟ / မနီလာ) & Real-time Burmese Subtitles for YouTube videos.
- Instant Watch (Free), 100% Free Picks, Recommended Feed, Explore Feed, and Related Videos.
- Android App Links (`https://watch.reclivo.cc/w/<id>`) with automatic resume support.
- Reclivo Cloud Watch Hours + BYOK (Gemini & OpenAI-compatible) support.
- Built-in In-App Updater with `RPATCH01` Delta Patcher and split-ABI APKs (~45 MB).
- Automatic sanitized crash reporting.
