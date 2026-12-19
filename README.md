# Landroid

Standalone build of the Android 17 Landroid Easter egg for Android 14 and later. The game, autopilot, and screensaver come from the [AOSP Android 17 release 2 source](https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-17.0.0_r2/packages/EasterEgg/).

Upstream revision `008444ab4b0b846a884dcbe6de97d8d5cd4e7451`.

- Application ID `com.x1co.android.easteregg`
- Minimum SDK 34, compile SDK 37, target SDK 34

[Download the APK from GitHub Releases](https://github.com/x1colegal/landroid-android17/releases/latest).

Open **Landroid** from the launcher and tap **AUTO** to toggle autopilot. Select **Landroid** in Android's screensaver settings to watch the ship fly on autopilot. The app also registers for Android's `PLATLOGO` intent. The device decides which activity opens when multiple apps match.

Flight progress notifications use Android 16 or later and require notification permission. Promoted notifications require Android 16.1 or later.

## Build

Install JDK 21, Gradle 9.7.1, Android SDK Platform 37, and Android SDK Build Tools 36.0.0. Set `ANDROID_HOME` and run this command from the project root.

```sh
gradle :app:assembleDebug
```

The debug APK is generated at `app/build/outputs/apk/debug/app-debug.apk`. Gradle resolves dependencies from Google Maven and Maven Central.
