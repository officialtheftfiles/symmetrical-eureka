# ZeroShorts — Open-Source Android YouTube Shorts Blocker

**ZeroShorts** is a lightweight, 100% offline, MIT-licensed Android app that blocks YouTube Shorts inside the official YouTube app and mobile browsers while leaving regular long-form YouTube videos, search, playlists, and subscriptions untouched.

ZeroShorts requests **no `INTERNET` permission**, contains **no ads or analytics**, and processes everything strictly on your device.

## Core Features

- **Real-Time YouTube Shorts Blocking (`ShortsAccessibilityService`)**: Detects YouTube Shorts view containers and the active Shorts tab inside the official YouTube app and closes them immediately.
- **Mobile Browser Shorts Blocking**: Detects `youtube.com/shorts` and `youtu.be/shorts` in Chrome, Firefox, Brave, Edge, Opera, Samsung Internet, and DuckDuckGo.
- **Configurable Block Actions**:
  - **Close Shorts Player** (sends Back so you stay in normal YouTube)
  - **Exit to Home Screen**
  - **Lock Phone Screen**
- **Strict Mode & Uninstall Protection (`BlockerDeviceAdminReceiver`)**:
  - Lock all blocker settings for 1 hour, 6 hours, 24 hours, or 7 days.
  - **Settings Tamper Guard** bounces you out of Android Settings if you try to disable ZeroShorts while Strict Mode is active.
  - Optional **Accountability PIN** (stored as a local SHA-256 hash) for trusted emergency unlocking.
- **Daily & Total Block Counter**: Tracks how many Shorts sessions were stopped locally.

## How to Build the APK

### Option 1: Android Studio (Recommended)
1. Unzip `ZeroShorts-Android-OpenSource.zip`.
2. Open Android Studio (Ladybug or newer) and select **Open** -> choose the `ZeroShorts` folder.
3. Let Gradle sync automatically.
4. Connect your Android phone (Android 9+ / API 28+) with USB Debugging enabled, or choose **Build > Build Bundle(s) / APK(s) > Build APK(s)** to generate `app-debug.apk`.

### Option 2: Build Automatically on GitHub (No Android Studio Needed)
1. Upload the unzipped `ZeroShorts` folder to a new GitHub repository.
2. Open the **Actions** tab and run the **Build Android APK** workflow (`.github/workflows/build-apk.yml`).
3. Download the compiled `ZeroShorts-debug-apk` artifact directly onto your phone and install it.

## First-Time Setup on Android (Android 13/14/15 Sideload Note)

When you sideload an APK that uses Accessibility Service on Android 13+, Android restricts Accessibility by default for sideloaded apps:
1. Install and open **ZeroShorts**.
2. Go to **Settings > Apps > ZeroShorts**, tap the **three-dot menu (⋮)** in the top-right corner, and tap **Allow restricted settings**.
3. Return to **ZeroShorts** and tap **Enable** for **Accessibility Service**, **Device Admin**, and **Ignore Battery Optimizations**.

## How to Uninstall Safely
If you activated **Device Admin**, deactivate it first before uninstalling:
1. Open **Settings > Security & privacy > More security settings > Device admin apps**.
2. Turn **Off** **ZeroShorts Uninstall Protection**.
3. Uninstall **ZeroShorts** normally.

## License
MIT License — see `LICENSE`.
