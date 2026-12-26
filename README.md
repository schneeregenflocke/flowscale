# Flowscale

[![CI](https://github.com/schneeregenflocke/flowscale/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/schneeregenflocke/flowscale/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/github/license/schneeregenflocke/flowscale)](LICENSE)

> **Note:** this app gets developed by vibe coding.

An Android app (APK): a continuous, visual numeric rating scale (NRS) as a patient-reported outcome measure (PROM). Its interface is German.

## Purpose

### Screenshots

<p align="center">
  <img src="docs/screenshots/main-screen.png" alt="The Flowscale main screen with the intensity value, plus and minus buttons, settings and the history chart" width="320">
</p>

### Features

- Record the intensity through the plus and minus buttons or the volume rocker
- A history chart with a configurable time window (1 to 120 min)
- CSV export of the collected data points
- The option "keep the screen on" for longer measuring sessions
- Local storage in Room and SQLite, no network access

#### Dependency licences

The [AboutLibraries](https://github.com/mikepenz/AboutLibraries) plugin generates the full list of every bundled third-party licence, and the app shows it under the info button (bottom right) → **Open-Source-Lizenzen**. It reads one licence per dependency, so code that a dependency took over under another licence needs an entry by hand in `app/aboutlibraries/`: ThreeTenBP inside the Kotlin standard library ([list by JetBrains](https://github.com/JetBrains/kotlin/blob/master/license/README.md)). Such a licence carries no `url`, because with one the app opens the browser instead of showing the text. Export the definitions by hand:

```sh
./gradlew :app:exportLibraryDefinitions
```

#### Licence

Flowscale stands under the [MIT licence](LICENSE) — copyright © 2026 Marco Peyer. See [NOTICE](NOTICE) for the third-party licences.

## Operations

### Build

#### Prerequisites

No step depends on the distribution:

- Git and any Java from version 8 on, to start `./gradlew`. Gradle downloads the JDK it builds with by itself, as [gradle/gradle-daemon-jvm.properties](gradle/gradle-daemon-jvm.properties) asks for; `JAVA_HOME` needs no setting.
- The [Android CLI](https://developer.android.com/tools/agents/android-cli), which replaces the deprecated `sdkmanager`. One call creates the SDK, accepts its licence and brings `adb`:

```sh
android --no-metrics sdk install platform-tools
export ANDROID_HOME="$HOME/Android/Sdk"   # the path `android info` prints; keep it in the shell profile
```

Gradle downloads the platform and the build tools on the first build, about 2.5 GB with its own cache. Android Studio is not needed.

#### Building the debug APK

```sh
./gradlew assembleDebug
```

The APK then sits under `app/build/outputs/apk/debug/app-debug.apk`.

#### Tests

```sh
./gradlew testDebugUnitTest          # unit tests
./gradlew connectedDebugAndroidTest  # instrumentation tests (a device or emulator is needed)
```
