# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

MastChain Mobile (package `com.jvdegithub.aiscatcher`, Gradle project name `AIS-catcher`) is an Android app
built on top of jvde-github's **AIS-catcher** native decoder. It receives AIS (ship) radio signals from an
RTL-SDR USB dongle (or a network `rtl_tcp` source), decodes them via a native C++ library, shows them on an
in-app map/dashboard, and can upload decoded NMEA data to the MastChain crowdsourced feed
(`https://api.mastchain.io/api/upload`), tagged with a GPS-derived H3 hex cell.

The repo is a fork/downstream of the upstream AIS-catcher-for-Android project with MastChain-specific
additions (GPS/H3, HTTP output manager, MastChain dashboard fragment) layered on top; upstream device support
for Airspy/HackRF/SpyServer/SoapySDR/ZMQ was trimmed from the Java/UI layer (native code for them still
builds, see below) so only RTL-SDR (USB) and RTL-TCP (network) are exposed to the user.

## Repo layout

- `app/src/main/java/com/jvdegithub/aiscatcher/` — Java app code (see Architecture below).
- `app/src/main/jni/` — native side, built via CMake/NDK. Contains git submodules for `AIS-catcher`,
  `libusb`, `rtl-sdr`, `airspyone_host`, `airspyhf`, plus the JNI glue in `JNI/AIScatcherNDK.cpp` and the
  build script `CMakeLists.txt`.
- `app/src/main/assets/webassets/` — another submodule; static web assets used by the in-app WebView map.
- `app/src/main/res/xml/preferences.xml` — the single source of truth for all `SharedPreferences` settings
  keys (device/RTL-SDR tuning, TCP/UDP output, MastChain HTTP output, GPS).
- `builds/` — pre-built, committed release APKs (not build output — these are checked in on purpose).
- `fastlane/metadata/` — Play Store style listing metadata (screenshots, descriptions) per locale.
- `.github/workflows/android.yml` — CI: builds + signs on every push/PR to `master`, publishes numbered
  GitHub releases and a rolling `Edge` pre-release from `master`.
- `.github/workflows/beta-release.yml` — builds an unsigned debug APK and publishes a GitHub pre-release
  whenever a `v*-beta` tag is pushed.

## Build & development

This is a native-inclusive Android Gradle project (NDK + CMake) with git submodules — both must be present
before Gradle will build.

```bash
# First-time setup: submodules must be cloned (recursive)
git submodule update --init --recursive

# Full build (compiles Java + native lib for all variants)
./gradlew build

# Faster iteration: just one variant
./gradlew assembleDebug
./gradlew assembleRelease

# Install debug build to a connected/emulated device
./gradlew installDebug

# Clean
./gradlew clean
```

Toolchain: NDK `24.0.8215888`, CMake `3.18.1+`, `compileSdk`/`targetSdk` 34, `minSdk` 23, JDK 17 (matches
CI), Gradle 8.9 (via `./gradlew`, no need to install Gradle separately). Native ABI is restricted to
`arm64-v8a` only (`ndk.abiFilters` in `app/build.gradle`) — do not assume other ABIs build or run.

**Tests**: there are currently no test sources in the repo (no `app/src/test` or `app/src/androidTest`
directories exist), despite JUnit/Espresso being declared as dependencies in `app/build.gradle`. If you add
tests, standard Gradle/AGP conventions apply: `./gradlew test` for JVM unit tests in `app/src/test/java/...`,
`./gradlew connectedAndroidTest` for instrumented tests in `app/src/androidTest/java/...`. There is no linter
configured beyond Android Lint (`./gradlew lint`).

Release signing (`app/build.gradle` → `signingConfigs.release`) points at `app/mastchain-release.keystore`
with a store/key password committed in plaintext in `build.gradle`. CI instead signs with a separate keystore
supplied via GitHub secrets (`SIGNING_KEY`, `ALIAS`, `KEY_STORE_PASSWORD`, `KEY_PASSWORD`) using
`ilharp/sign-android-release`, so the in-repo keystore config is effectively a local/manual-build path.

## Architecture

### Native layer (C++ / JNI)

`AIScatcherNDK` is a single shared library built from CMake, statically pulling in the AIS-catcher decoder
plus device backends (`libusb`, `rtl-sdr`, `airspyhf`, `airspyone_host`) as submodules under
`app/src/main/jni/`. `JNI/AIScatcherNDK.cpp` is the only file that isn't a submodule — it's the glue exposing
the native surface to Java. The native lib actually still contains code for HackRF/SoapySDR/SpyServer/ZMQ
device backends (see `add_definitions` and source list in `CMakeLists.txt`), but the Java/UI layer
(`DeviceManager`) only ever offers `RTLSDR` and `RTLTCP` (`DeviceManager.DeviceType`) — the other device
paths are dead from the app's perspective.

`AisCatcherJava` (`AisCatcherJava.java`) is the entire native ABI surface: a set of `static native` methods
(`createReceiver`, `Run`, `Close`, `applySetting`, `createUDP`, `createTCPlistener`, `createSharing`,
`setLatLon`, …) plus static callback methods (`onNMEA`, `onMessage`, `onStatus`, `onError`, `onUpdate`) that
native code calls back into. Java-side listeners register via `AisCatcherJava.registerCallback(AisCallback)`.
`AisCatcherJava.Statistics` is a native-backed counter block (messages by type, bytes received) read directly
by UI code — there's no Java-side aggregation, it mirrors native state.

The receiver is created once per USB/TCP source; settings are pushed into native via
`AisCatcherJava.applySetting(category, key, value)`, where `category`/`key` come from splitting a
`SharedPreferences` key's first character from the rest (see Settings conventions below) — this is how the Java
preference keys map onto native config options, so preference key names are not arbitrary.

### Java layer

- **`MainActivity`** — single-activity app; owns the bottom nav bar (`Map/Stats`, Clear, Source, MastChain)
  and swaps fragments in `fragment_container`. Loads `AIScatcherNDK` and calls `AisCatcherJava.Init(port)` in
  a static initializer (this runs once per process, before any `Activity` instance exists). Implements both
  `AisCatcherJava.AisCallback` and `DeviceManager.DeviceCallback`. Decides `legacyVersion` (pre-Android-Q) to
  choose between `StatisticsFragment` (legacy, non-map UI) and `WebViewMapFragment` (map UI); the MastChain
  dashboard (`MastChainStatsFragment`) is reached via a nav item and pushed onto a manual back-stack
  (`onBackPressed` special-cases it). Also globally disables TLS certificate/hostname verification
  (`HttpsURLConnection.setDefaultSSLSocketFactory`/`setDefaultHostnameVerifier`) at startup for map tiles and
  the MastChain API — be aware of this when reasoning about anything HTTPS-related in this app.
- **`AisService`** — foreground `Service` that owns the actual receive loop: starts native `Run()` on a
  background thread, holds a wake lock while running, and posts a foreground notification. Started via
  `Intent` extras (`source`, `USB` fd, `CGFWIDE`, `MODELTYPE`, `FPDS`) from `MainActivity.onPlayStop()`.
  Completion is signalled back to `MainActivity` via `LocalBroadcastManager` (action `"message"`), not a bound
  service callback.
- **`DeviceManager`** — enumerates USB devices against `res/xml/usb_device_filter.xml` and exposes exactly
  two logical `DeviceType`s (`RTLSDR`, `RTLTCP`); handles USB attach/detach broadcast + permission flow.
- **`Settings`** — an `AppCompatActivity` hosting a `PreferenceFragmentCompat`
  (`R.xml.preferences`) plus static helpers used by the rest of the app (`Apply`, `getModelType`,
  `getAutoStart`, …). `Settings.Apply(context)` is the single place that reads all current preferences and
  pushes them into native (`SetDevice`, `SetRTLbandwidth`, `SetUDPoutput`, `SetTCPListener`, `SetSharing`) and
  starts/stops `HttpOutputManager` (`SetHttpOutput`) — if you add a new tunable, it needs a case here.
- **`HttpOutputManager`** — singleton that batches decoded NMEA sentences and POSTs them to the configured
  HTTP(S) endpoint (MastChain, or Community Hub-compatible) on a fixed interval, in one of three wire formats
  (`NMEA`, `AISCATCHER`, `MINIMAL` JSON envelope). Also disables TLS verification for its own connections.
  Independent of/parallel to the older "Community Hub" `sSHARING`/native `createSharing` path.
- **`LocationHelper`** — singleton wrapping `FusedLocationProviderClient` (falls back to
  `LocationManager`/`GPS_PROVIDER` if Play Services is unavailable) to drive the station's GPS position. Every
  fix is converted to an H3 resolution-5 hex ID (Uber H3 library, with a hand-rolled lat/lon-grid fallback if
  H3 isn't available) and pushed into native via `AisCatcherJava.setLatLon`. Exposed as both an instance and
  static convenience accessors (`LocationHelper.sLatitude()` etc.) so fragments can read the singleton without
  holding a reference.
- **`ui/main/`** — `MastChainStatsFragment` (MastChain dashboard: uptime estimate, live reception stats, GPS/H3,
  upload stats, feed/community-share toggles), `StatisticsFragment` (legacy pre-map UI), `WebViewMapFragment`
  (map view backed by the `webassets` submodule).

### SharedPreferences key convention

Preference keys use a single-letter category prefix + the setting name, and `Settings.SetDevice`/`applySetting`
split on the first character to build native calls — this is a real convention, not just style:

| Prefix | Category |
|---|---|
| `r` | RTL-SDR tuning (rate, tuner, bias-tee, frequency offset, bandwidth) |
| `t` | TCP/RTLTCP source config (host, port, protocol, rate, tuner) |
| `u1` | UDP output #1 (host, port, JSON toggle) |
| `s1` | TCP listener (NMEA server) |
| `s` | app-level settings (auto-start, keep-screen-on, community sharing) |
| `o` | "other"/native decoder options (CGF width, model type, fixed-point downsampling) |
| `h` | MastChain/HTTP output (`HttpOutputManager`: URL, username, password, station ID, interval, protocol) |
| `g` (`gpsENABLE`) | GPS toggle (`LocationHelper`) |

## History: hardcoded credentials

`Settings.setDefault()`, `HttpOutputManager`'s `DEFAULT_*` constants, `res/xml/preferences.xml`
(`android:defaultValue`), and a placeholder string in `fragment_mastchain_stats.xml` used to hardcode a real
personal MastChain login (email, a password-shaped token, and station ID), applied automatically on first
run. This contradicted the repo's own `README.md`, which claims community builds ship with these fields
blank. It has been fixed — all four spots now default to an empty string/placeholder — but if you see a
real-looking email/token/station-ID default reappear in any of those files (or in a new HTTP-output-adjacent
feature), it's a regression of this same issue, not a new one.
