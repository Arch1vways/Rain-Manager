![Rain Manager](banner.png)

# Rain Manager

A modern Android manager for **LSPosed / Xposed modules** and **custom GitHub repositories**. Browse the Xposed module index, add any GitHub developer as a live source, track updates, and install releases with Root, Shizuku, or the standard Android installer.

Forked from [rushiranpise/lsposed-modules-manager](https://github.com/rushiranpise/lsposed-modules-manager) with a redesigned interface, custom GitHub author sources, APK icon extraction, banner previews, and selectable app icons.

## Features

- **Universal Sources:** Browse the official Xposed Modules repository and add any **GitHub user or organization** as a custom source to track and install their releases in one place.
- **Flexible Installation:** Install and batch-update APKs using **Root** (`libsu`), **Shizuku**, or the **system package installer**, or save release APKs directly to Downloads without installing.
- **Smart Release Tracking:** Automatically checks source repositories and mirrors to pick the newest release, displays target `libxposed` API levels, and tracks installed modules and available updates.
- **Rich Module Pages:** Automatically resolves repository banners and extracts real icons from release APKs, renders Markdown READMEs and changelogs, and includes built-in **README translation**.
- **Clean Material 3 UI:** Built with Jetpack Compose featuring Home, Sources, Installed, and Library tabs, custom themes, localization, and **selectable app icons** (Default, Default+, Simple, Cardboard).

## Requirements

- Android 8.0+ (`minSdk 26`)
- Optional: **Root** or **Shizuku** for silent one-tap installs and batch updates

## How to Build

### Prerequisites

- **JDK 21** or newer
- **Android SDK** (Platform 36 / 37 and Build-Tools 36.0.0)
- `ANDROID_HOME` set to your Android SDK directory

### Build Steps

1. Clone the repository:
   ```bash
   git clone https://github.com/Arch1vways/Rain-Manager.git
   cd Rain-Manager
   ```

2. Build the release APK:

   **Windows (PowerShell):**
   ```powershell
   $env:ANDROID_HOME = "C:\android-sdk"
   .\gradlew.bat assembleRelease
   ```

   **Linux / macOS:**
   ```bash
   export ANDROID_HOME="$HOME/Android/Sdk"
   ./gradlew assembleRelease
   ```

3. The built APK will be located at `app/build/outputs/apk/release/app-release.apk`.

## License

Licensed under the [MIT License](LICENSE).
