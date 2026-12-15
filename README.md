# lifeflow

[![Build lifeflow APK on GHbuilder](https://img.shields.io/badge/Build%20APK-GHbuilder-2563eb?style=for-the-badge&logo=android)](https://gh-builder-android.github.io/GHbuilder/?repo=rgold8384-hub%2Fmy-app)

> Built with **[GHbuilder](https://gh-builder-android.github.io/GHbuilder/)** — Free Open-Source Android APK & Play Store AAB Studio.

## Build Automatically with GitHub Actions

Every push or manual run in this repository compiles a signed Android **APK** automatically using GitHub Actions (self-contained Android Gradle workflow — zero external dependencies):

1. Open the **Actions** tab in this repository and run **Build Android App (GHbuilder)** (or push a change to `web/index.html`).
2. Download your compiled APK / Play Store bundle directly from **Releases** or the workflow **Artifacts**.
3. Or click the badge above anytime to open and customize this repository inside **GHbuilder Studio**.

## App Configuration

- **Package ID:** `com.lifeflow.manager`
- **Source:** `web/index.html` (Offline Web Bundle)
- **Output Format:** `apk` (release)
