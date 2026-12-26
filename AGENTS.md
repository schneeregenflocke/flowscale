# Flowscale

An Android app (APK): a continuous, visual numeric rating scale (NRS) as a patient-reported outcome measure (PROM).

## Architecture

### Stack

- Native Android (Kotlin, Jetpack Compose)
- AGP with built-in Kotlin (no separate `kotlin-android` plugin)
- The Compose compiler plugin (`kotlin-compose`) gets applied separately
- `FlowscaleApplication` holds the Room database as a singleton; ViewModels reach it through `getApplication<FlowscaleApplication>().database`
- An iOS port should stay possible in the long run (KMP as an option)

## Decisions

- UI texts: German (localisation later). The CSV export header follows them — it is content for the user, not for us.
- Dependencies and SDK versions: always the newest stable one; never pin a version without a reason, being updatable comes first.

## Operations

### Build

#### Prerequisites

The prerequisites stand in [README.md](README.md#prerequisites).

#### Building and testing

```sh
./gradlew assembleDebug
./gradlew testDebugUnitTest        # unit tests, no device needed
./gradlew connectedDebugAndroidTest # instrumentation tests, a device must be connected
```

### Starting the emulator

```sh
QT_QPA_PLATFORM=xcb $ANDROID_HOME/emulator/emulator -avd Flowscale -gpu auto &
```

On a Wayland desktop `QT_QPA_PLATFORM=xcb` is needed because the Android emulator brings no Wayland Qt plugin and must run over XWayland.

Wait until it has booted, then install and start the app:

```sh
adb install app/build/outputs/apk/debug/app-debug.apk
adb shell am start -n com.flowscale.app/.MainActivity
```

### A physical device

1. Switch on USB debugging on the Android device (settings → about phone → tap the build number 7 times → developer options → USB debugging)
2. Connect the device by USB
3. Check with `adb devices` that it gets recognised
4. `adb install app/build/outputs/apk/debug/app-debug.apk`

On `INSTALL_FAILED_UPDATE_INCOMPATIBLE` (a different signing key): `adb uninstall com.flowscale.app` first, then install again.

### Diagnosis

#### Inspecting the database

The app stores its data points in a Room and SQLite database (`flowscale.db`) on the device. List the files:

```sh
adb shell "run-as com.flowscale.app ls -la databases/"
```

Copy the database to the host and query it locally (sqlite3 is usually not available on the device):

```sh
adb shell "run-as com.flowscale.app cat databases/flowscale.db" > /tmp/flowscale.db
sqlite3 /tmp/flowscale.db "SELECT COUNT(*) FROM intensity_records;"
sqlite3 /tmp/flowscale.db ".schema intensity_records"
sqlite3 /tmp/flowscale.db "SELECT * FROM intensity_records ORDER BY recordedAt ASC LIMIT 10;"
```

`adb install` keeps the app data (same signing key). Data goes only on `adb uninstall`, an incompatible signature or an explicit "clear data".

#### Screenshots from the CLI

From the emulator or a device alike; `screenshots/` is gitignored:

```sh
mkdir -p screenshots
adb exec-out screencap -p > screenshots/flowscale.png
```
