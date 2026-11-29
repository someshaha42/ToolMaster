# Tool Master

Standalone Android media crop tool built with **Kotlin** and **Jetpack Compose** for **Android 16–17 (API 36–37)** on **ARM64 (`arm64-v8a`)** devices.

## Features

- **Universal Crop Tool**: Non-destructive image and video cropping with independent selection aspect ratios, touch pan/crop, undo/redo, live crop preview, timeline trimming, custom bitrate/codec/container export, and recent crop projects.
- **Device Capability Checks**: Automatic hardware/software codec capability badges (`✓ Supported` / `✕ Unsupported`) with safe fallbacks.
- **Metadata Inspector**: Instant inspection of media Bitrate, Codec, Size, Resolution, and Audio Channel details.

## GitHub Actions APK Build

This project includes ready-to-use GitHub Actions workflows in `.github/workflows/`:

- `.github/workflows/build-apk.yml` — Automatically builds `ToolMaster-debug.apk` on push or manual **Run workflow**, uploads the `ToolMaster-Debug-APK` artifact, and publishes a GitHub Release.
- `.github/workflows/android-debug-apk.yml` — Builds and uploads the `ToolMaster-Debug-APK` workflow artifact.
- `.github/workflows/ui-protection.yml` — Verifies protected UI files against `protection/ui-baseline.sha256`.

> **Important:** Make sure the hidden `.github/workflows/` folder is included when pushing to GitHub (browser drag-and-drop file uploads often skip hidden `.github` folders; push with Git or upload `.github/workflows/*.yml` directly so the **Actions** tab detects the APK workflows).
