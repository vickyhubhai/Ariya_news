# Ariya v1.2.0 Red Moon is Here! 🌙

A major design, stability, performance, and architecture update for Ariya. This release introduces the new Haze Glass design system, improved privacy controls, a redesigned artist experience, more reliable downloads, and significant internal cleanup.

## ✨ Highlights

### 🎨 Haze Glass Design System
- Real backdrop blur for the navigation toolbar, search pill, and mini-player.
- New blur radius and glass opacity controls.
- Dynamic glass tint based on blur intensity.
- Fluid search and tab indicator animations.
- Shared glass FAB and action-row components across playlist, album, and artist screens.

### 🕶 Spoiler Veil
- Hide sensitive tokens, API keys, and private values behind a blurred veil.
- Tap to reveal with a custom particle animation.
- Improved accessibility handling with no sensitive data leakage through TalkBack.

### 🎤 Artist Screen Redesign
- Reworked artist hero section and statistics.
- New four-button action row.
- Cleaner transparent top bar.
- Improved scrolling and touch behavior.

### 🛡 SponsorBlock Improvements
- Shows a lightweight confirmation when a segment is automatically skipped.
- Prevents repeated notifications for the same segment.
- Remains silent for Listen Together guest playback.
- Existing SponsorBlock preferences are fully respected.

### ⬇️ More Reliable Downloads
- Fixed downloads getting stuck at 99%.
- Fixed resumed downloads failing with HTTP 403 when partial data was already cached.
- Improved cached-length detection for resumed downloads.

## ⚡ Performance

- GPU-based blur with dirty-flag optimization.
- CPU blur processing is skipped when unnecessary.
- Palette extraction optimized with 128px downscaling.
- Splash and palette processing now reuse buffers.
- Audio analysis reuses peak buffers to reduce allocations.

## 🛠 Fixes

- Fixed touch handling and unclickable controls across sheets.
- Fixed artist scrolling issues.
- Restored child touch handling in the navigation host.
- Improved player overlay layering and back-navigation behavior.
- Improved player hit-testing.
- PaxSenIX lyrics provider is disabled by default and now uses a proper API-key dialog.
- Lyrics provider ordering is respected.
- Improved localization and duplicate-string handling.
- Added Italian localization updates.
- Improved Cyrillic-safe duplicate checking.
- Restored the translators section in About.

## 🧱 Architecture

- Decomposed the monolithic `MainActivity` into focused components.
- Centralized navigation-controller ownership.
- Extracted intent routing and service binding.
- Moved global dialogs and player overlay handling into dedicated hosts.
- Split the application shell into focused application and scaffold components.
- Removed approximately 3,600 redundant files and 500 MB of duplicated application code.
- Retained a single production player implementation.

## ⚠️ Known Issues

- Apple Music search suggestions are implemented at the data layer but are not yet visible in the search UI.
- Album descriptions from Wikipedia remain deferred because the current album screen has no suitable description surface.
- Region-dependent stream resolution may cause additional initial buffering.
- Creating or editing Spotify playlists directly in Ariya is currently unsupported.

## 📦 Downloads

### FOSS
- **ARM64:** `Ariya-v1.2.0-FOSS-ARM64.apk`
- **Universal:** `Ariya-v1.2.0-FOSS-Universal.apk`

### GMS
- **ARM64:** `Ariya-v1.2.0-GMS-ARM64.apk`
- **Universal:** `Ariya-v1.2.0-GMS-Universal.apk`

---

### 🌙 Red Moon

Thank you for using **Ariya**.

Enjoy the new experience. 🎵
