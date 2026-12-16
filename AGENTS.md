# AGENTS.md

> **QR-Flow** is a privacy/security fork of QRieux (applicationId `com.flowmaticc.qrflow`). Scanning uses ZXing (no ML Kit, no Google services) and the app must never request the INTERNET permission. Security heuristics live in `commonMain/.../security/QrRiskAnalyzer.kt`; privacy settings and incognito in `history/HistoryRepository.kt` (`PrivacySettings`, `recordHistory`).

This file provides guidance to AI Agents working on this project

**⚠️ Public repo** — never commit secrets, API keys, or credentials to GitHub.

## App Focus

QR/barcode scanner designed for elderly and non-tech users. Priorities:

- **Simplicity** - minimal UI, obvious actions, large touch targets
- **No ads** - clean experience, no distractions
- **Security** - no tracking, minimal permissions, offline-capable

## Build Commands

```bash
just android-debug              # Build debug APK
just android-release            # Build release bundle (requires key.properties)
just ios-framework-debug        # Build iOS debug framework for simulator
just ios-framework-release      # Build iOS release framework
just ios-run                    # Build + install on connected iPhone
just gen-android-screenshots    # Generate Android screenshots (--skip-build, --locale=xx)
just gen-ios-screenshots        # Generate iOS screenshots (--skip-build, --locale=xx)
just test                       # Run all unit tests
just test-class <fully.qualified.ClassName>  # Run single test class
just screenshot-record          # Record/update Roborazzi screenshot baselines
just screenshot-verify          # Verify screenshots against committed baselines
just e2e-install                # Install E2E dependencies (bun)
just e2e-android                # Run E2E tests on Android (pass wdio args)
just e2e-ios                    # Run E2E tests on iOS (pass wdio args)
just e2e-android-full           # Build APK + run E2E tests
just e2e-clean                  # Remove E2E artifacts and logs — always use this, not rm -rf
# Example: just e2e-android --spec specs/scan-from-gallery.spec.ts
```

**Version bump** (must update both platforms):

- Android: `composeApp/build.gradle.kts` — `versionCode` and `versionName`
- iOS: `iosApp/iosApp/Info.plist` — `CFBundleShortVersionString` and `CFBundleVersion`
- iOS ShareExtension: `iosApp/iosApp.xcodeproj/project.pbxproj` — `MARKETING_VERSION` and `CURRENT_PROJECT_VERSION` (both configs); must match the app or App Store Connect rejects the build

**Debug vs Release:**

- Debug build has applicationId suffix `.dev` and app name "QR-Flow Dev" (can install alongside release)

## Architecture

QR scanner app using Kotlin Multiplatform + Compose Multiplatform. Supports Android and iOS.

### Source Sets

- **commonMain** - Shared code (QrContentType, Platform expect declarations)
- **androidMain** - Android implementation (CameraX, ML Kit, Android-specific UI)
- **iosMain** - iOS implementation (AVFoundation, Vision framework, iOS-specific UI)

### Key Components

**Common:**

- **util/QrContentType.kt** - Sealed class that parses QR content into URL/Email/Phone/Text types
- **Platform.kt** - Expect declarations for platform functions (vibrate, openUrl, share, etc.)

**Android (androidMain):**

- **App.kt** - Root composable; manages camera permission state and scan results
- **scanner/CameraPreview.kt** - CameraX preview with flash toggle and scan overlay UI
- **scanner/QrAnalyzer.kt** - ML Kit barcode analyzer (ImageAnalysis.Analyzer impl)
- **ui/ScanResultSheet.kt** - Displays scanned content with context-aware actions
- **ui/PermissionScreen.kt** - Camera permission request UI

**iOS (iosMain):**

- **App.ios.kt** - iOS root composable with AVFoundation camera permission handling
- **scanner/CameraPreview.ios.kt** - AVCaptureSession preview with Vision barcode scanning
- **scanner/GalleryScanner.ios.kt** - Vision framework barcode scanning for images
- **PhotoPicker.ios.kt** - UIImagePickerController for photo selection

### Brand Color

Primary: `#4A90D9` (blue) — defined in `ui/theme/Theme.kt`, used in the UI.

App icon: same look as Garbillo — `#101010` background, lime `#CAFF33` line art (camera
viewfinder + QR finder patterns). Source of truth is the vector
`composeApp/src/androidMain/res/drawable/ic_launcher_foreground.xml`; `art/app-icon.svg` mirrors
it and the PNGs (`app-icon.png`, `art/playstore-icon.png`, fastlane `icon.png`, iOS `AppIcon.png`)
are rendered from that SVG.

### Tech Stack

**Shared:**

- Compose Multiplatform for UI
- Compose Material3 + Material Icons Extended

**Android:**

- CameraX for camera capture
- ML Kit Barcode Scanning for QR detection
- Accompanist Permissions for runtime permission handling

**iOS:**

- AVFoundation for camera capture
- Vision framework for barcode scanning (built-in, no extra dependencies)
- UIImagePickerController (UIKit) for photo picker

### Localization

Use `stringResource(R.string.xxx)` for all user-facing strings. 20 languages supported.

**Workflow:** when adding/changing strings for a feature, only edit English (`values/`) files. Once the feature is complete, launch the `translator` agent to translate all locales.

Android strings: `composeApp/src/androidMain/res/values-{code}/strings.xml`
Codes: (default=en), `ar`, `bn`, `de`, `es`, `fr`, `hi`, `in` (Indonesian), `it`, `ja`, `ko`, `pt-rBR`, `ru`, `sw`, `ta`, `th`, `tr`, `ur`, `vi`, `zh-rCN`

### Manual Testing

Open `examples/test-qr-codes.md` to test all supported QR types (URLs, emails, phones, text).

### Screenshot tests (Roborazzi)

JVM-only Compose snapshot tests for the Android side. Run on Robolectric — no
emulator. Tests live in `composeApp/src/androidUnitTest/kotlin/.../screenshot/`,
baselines in `composeApp/src/androidUnitTest/snapshots/`.

Matrix per test method: SDK (30, 34) × theme (light, dark) × locale (en, ar, ja)
= 12 PNGs. SDK 30 covers the pre-Material-You color-scheme branch; SDK 34
covers dynamic color. Arabic covers RTL layout; Japanese covers CJK font fallback.

```bash
just screenshot-record    # update baselines after intentional visual change — review diff before committing
just screenshot-verify    # fail on any pixel diff vs committed baselines
```

`just test` runs screenshot tests too but never fails on diff — only
`screenshot-verify` diffs. Adding a new screen: create a `*ScreenshotTest.kt`
using `captureMatrix(...)` from `ScreenshotMatrix.kt`.

### E2E Tests

**ALWAYS run E2E tests after implementing a new feature or modifying UI behavior.** Build the app with `--no-build-cache` first, then run relevant specs.

**Build cache gotcha:** Gradle's build cache (`~/.gradle/caches/`) survives `:composeApp:clean`. After code changes, always use `--no-build-cache` to avoid stale dex files:
```bash
./gradlew clean :composeApp:assembleDebug --no-build-cache  # Android
xcodebuild -scheme iosApp ... clean build                    # iOS — use 'clean build', not just 'build'
```
If `just android-debug` shows all tasks "UP-TO-DATE" or "FROM-CACHE" after code changes, that's a red flag.

Appium + WebdriverIO v9 (TypeScript) in `e2e/`. Requires a built app.

**Android runs against a pinned emulator, never a plugged-in phone.** `just
e2e-android` boots the `qrieux-e2e` AVD (API 36, `google_apis`, x86_64) defined
in `scripts/e2e_emulator.sh`, wiping user data first so every run starts from
the same state. `just e2e-emulator-ensure` creates the AVD and installs the
system image on a fresh machine. Use `just e2e-android-fast` to reuse a
running emulator while iterating — it skips the wipe, so treat a failure there
as suspect until reproduced with the full recipe.

Do not run these specs against a physical device. MediaStore on a real phone
refuses to serve adb-pushed fixtures to the app (`FileNotFoundException: No
item at content://...`), so every gallery and share spec fails for reasons that
have nothing to do with the app. `appium:udid` and the `ADB` helper both pin
`emulator-5554` to keep that from happening by accident.

- Config: `e2e/wdio.shared.conf.ts` (shared), `wdio.android.conf.ts`, `wdio.ios.conf.ts`
- Helpers: `e2e/helpers/screens.ts` (dispatcher), `screens.android.ts`, `screens.ios.ts`
- Specs: `e2e/specs/` — all specs run on both platforms
- On failure: screenshot, page source XML, device logs auto-saved to `e2e/artifacts/<timestamp>-<platform>/<test>/`
- Appium/wdio logs: `e2e/logs/`
- Env overrides: `E2E_APP_PATH`, `E2E_DEVICE_NAME`, `E2E_PLATFORM_VERSION`, `E2E_DEVICE_SERIAL` (adb target), `E2E_EMULATOR_WINDOW=1` (show the emulator window)
- Shell out to adb through `ADB` from `e2e/helpers/adb.ts`, never a bare `adb` — a bare call picks the wrong device when a phone is attached
- **iOS selectors**: prefer `testTag` (maps to `accessibilityIdentifier`, use `~tag_name` in Appium). Add `.semantics { testTag = "name" }` in Compose and select with `$('~name')`. This is locale-agnostic — avoids hardcoded English text in selectors.
- **Android selectors**: `testTagsAsResourceId` doesn't work in Compose Multiplatform, so use text/label matching via UiSelector
