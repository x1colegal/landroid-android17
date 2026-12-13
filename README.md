# Landroid

Standalone version of Landroid from the CinnamonBun module of Android Easter Eggs. The game opens from the launcher and uses the package name `com.dede.android_eggs`.

- Minimum Android version — Android 14 (API 34)
- Compile SDK — Android 17 (API 37)
- Target SDK — 34

With JDK 21, Gradle 9.7.1, Android SDK Platform 37, and Build Tools 36.0.0 installed, run this command from the project root.

```sh
gradle :app:assembleDebug
```

The debug APK is generated at `app/build/outputs/apk/debug/app-debug.apk`. Gradle resolves dependencies from Google Maven and Maven Central.

[Original CinnamonBun source](https://github.com/hushenghao/AndroidEasterEggs/tree/8cb238369fbaadfa5d585adcd9fcd381d605d6ad/eggs/CinnamonBun)

The **AUTO** button toggles autopilot. Flight notifications require user permission. Promoted notifications and progress indicators depend on the Android version.

The `com.android.internal.category.PLATLOGO` intent filter lets Android find the game after you long-press the Easter egg logo. Android determines which activity opens when multiple activities match.

The `DreamUniverse` service is enabled at installation and registers Landroid as a screensaver with autopilot.
