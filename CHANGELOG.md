# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [4.4.0] - 2026-12-02

- `rn-linkrunner` peer dependency raised to `^4.4.0`, which bundles Android SDK 5.4.0. Adds `setPreinstallAttribution(campaign, partner, siteId)` for OEM preload campaigns (call it before `init`; it does nothing on iOS). On Android the SDK also reads OEM preload markers on its own during init. Run a native rebuild (`npx expo prebuild --clean` or an EAS build) after upgrading.

## [4.6.0] - 2026-12-15

### Changed

- `rn-linkrunner` peer dependency raised to `^4.4.0`, which bundles Android SDK 5.4.0. Adds `setPreinstallAttribution(partner, campaign, siteId)` for OEM preloads: `partner` is required, `campaign` and `siteId` are optional (call it before `init`; it does nothing on iOS). On Android the SDK also reads OEM preload markers on its own during init; a plain value in a preload file is read as the partner, matching the format of existing `pre_install` files. Run a native rebuild (`npx expo prebuild --clean` or an EAS build) after upgrading.

- `rn-linkrunner` peer raised to `^4.6.0`, which uses Android SDK 5.6.0 and iOS SDK 5.5.0. `device_data` now carries build facts (debuggable flag, installer, emulator, App Store environment) so Linkrunner can tell a local or test build from a store install. No API changes. Run a native rebuild after upgrading.

## [4.5.0] - 2026-12-15

### Changed

- `rn-linkrunner` peer raised to `^4.5.0`, which uses Android SDK 5.5.0 and iOS SDK 5.4.0. `getAttributionData` and `handleDeeplink` no longer wait for init on a new install, so attribution and deferred deeplinks arrive sooner on the first launch. No API changes. Run a native rebuild after upgrading.

## [4.4.0] - 2026-12-15

### Changed

- `rn-linkrunner` peer dependency raised to `^4.4.0`, which uses Android SDK 5.4.0 and iOS SDK 5.3.3. The Android SDK is much smaller (about 397 KB instead of 1,179 KB in an app with no other libraries) and no longer pulls in AndroidX, Retrofit, OkHttp, Gson or WorkManager. If your app uses any of these without declaring them itself, add them to your `build.gradle`. No API changes. Run a native rebuild (`npx expo prebuild --clean` or an EAS build) after upgrading.

## [4.3.3] - 2026-12-14

### Fixed

- `rn-linkrunner` peer dependency raised to `^4.3.3`, which uses Android SDK 5.3.1. The Play install referrer is no longer read on the main thread. Android SDK 5.3.0 and earlier made a blocking binder call to the Play Store inside a callback that Android delivers on the main thread, so a slow Play Store could block the UI during `init` and cause ANRs ("Input dispatching timed out", "Slow Binder call" in `BaseProxy`). iOS is unchanged. No API changes. Run a native rebuild (`npx expo prebuild --clean` or an EAS build) after upgrading.

## [4.3.2] - 2026-12-10

### Fixed

- `rn-linkrunner` peer dependency raised to `^4.3.2`, which bundles iOS SDK 5.3.2. That fixes the App Store Connect rejection ITMS-91064 ("NSPrivacyTracking must be true if NSPrivacyTrackingDomains isn't empty") seen on builds with 5.3.1. The SDK's privacy manifest now sets `NSPrivacyTracking` to `false` with no tracking domains. Collected data types are unchanged, and the IDFA is still read only after ATT is authorised. No API changes. `rn-linkrunner` 4.3.2 also bundles the iOS SDK inside the package, so iOS builds no longer need CocoaPods trunk (read-only since 2 December 2026). No app config changes needed. Run a native rebuild (`npx expo prebuild --clean` or an EAS build) after upgrading.

## [4.3.1] - 2026-11-24

### Changed

- `rn-linkrunner` peer dependency raised to `^4.3.1`, which bundles iOS SDK 5.3.1. The iOS SDK now ships an Apple privacy manifest (`PrivacyInfo.xcprivacy`) that declares the data it collects and its use of `UserDefaults`, so it shows up in your app's privacy report and App Store Connect no longer flags it as missing. No API changes. Run a native rebuild (`npx expo prebuild --clean` or an EAS build) after upgrading.

## [4.3.0] - 2026-11-17

### Changed

- `rn-linkrunner` peer dependency raised to `^4.3.0`. That release runs Android SDK calls off the main thread and bundles native Android SDK 5.3.0 and iOS SDK 5.3.0. Requests are saved to an on-device queue and sent in order while the app runs, so they survive the app being killed or going offline. On Android this replaces one WorkManager job per call, which could start the app in the background and cause ANRs. Run a native rebuild (`npx expo prebuild --clean` or an EAS build) after upgrading.

### Fixed

- Android: a tracked event or payment keeps the user id from when it was tracked, so events still waiting to be sent are no longer sent under a user who signed in later.
- Android: sending no longer slows to about 1 request every 2 seconds while the app's main thread is busy.
- Release builds no longer write the project token or user details (name, email, phone) to logcat or the console. The native SDKs log only when debug is on, and mask those values even then.

## [4.2.0] - 2026-11-14

### Added

- The SDK now reads the Meta (Facebook) SDK's anonymous ID when your app bundles the Meta SDK, and sends it with `init`, `signup`, `trackEvent` and `capturePayment`. The backend forwards it to Meta as `anon_id`, giving Meta the same match key it already has from the Meta SDK on the device. No app code changes and no new dependency: the lookup resolves at runtime and sends nothing when the Meta SDK is absent.
- New config plugin option `collectMetaAnonymousId`. It is on by default; set it to `false` and the plugin writes the opt-out flag into both `AndroidManifest.xml` and `Info.plist`, which Expo apps cannot edit by hand.

### Changed

- `rn-linkrunner` peer dependency raised to `^4.2.0`, which bundles native Android SDK 5.2.0 and iOS SDK 5.2.0. Run a native rebuild (`npx expo prebuild --clean` or an EAS build) after upgrading.

## [4.1.0] - 2026-11-13

- Added the `privacyMode` plugin option for apps directed at children (COPPA, Apple Kids Category, Google Play Families). When `true`, the plugin does not add `NSUserTrackingUsageDescription` or the SKAdNetwork keys (`NSAdvertisingAttributionReportEndpoint`, `AttributionCopyEndpoint`) to `Info.plist` on iOS, and removes the `com.google.android.gms.permission.AD_ID` permission on Android with `tools:node="remove"`. The option only changes native config. Also pass `privacyMode: true` as the last argument of `linkrunner.init(token, secretKey, keyId, disableIdfa, debug, privacyMode)` from `rn-linkrunner`, which stops the SDK from collecting device-level identifiers. Raised the `rn-linkrunner` peer dependency to `^4.1.0`, the release that adds `privacyMode` and bundles native Android SDK 5.1.0 and iOS SDK 5.1.0. Run a native rebuild (`npx expo prebuild --clean` or an EAS build) after changing the option.

## [4.0.0] - 2026-11-08

- Raised the `rn-linkrunner` peer dependency to `^4.0.0`. That release sends payments through `trackEvent`: put `amount`, `paymentId`, `currency`, `userId` and an optional `status` in `eventData`, for example `linkrunner.trackEvent("FIRST_PAYMENT", { amount: 1200, paymentId: "bk_10231", currency: "INR", userId: "user_123" })`. `capturePayment` and `removePayment` are deprecated: they still work as before and show a warning in your editor, and will be removed in a future major version, so move those calls to `trackEvent`. It bundles native Android SDK 5.0.0 and iOS SDK 5.0.0. Run a native rebuild (`npx expo prebuild` or an EAS build) after upgrading.

- When you move payments to `trackEvent`, pass your old payment type as the event name in uppercase exactly as before (for example `FIRST_PAYMENT`) to keep existing dashboard mappings. A new name such as `purchase` needs a new mapping. See the `rn-linkrunner` 4.0.0 changelog.

## [3.6.5] - 2026-11-02

- Raised the `rn-linkrunner` peer dependency to `^3.4.2`, which bundles native iOS SDK LinkrunnerKit 4.3.2. Fixes SKAdNetwork postbacks arriving with no conversion value on iOS 17.4 and above, so installs from SKAdNetwork-signed networks such as Meta and Google now carry the conversion value again. No API changes. Android SDK stays on 4.4.0. Update `rn-linkrunner` to 3.4.2 or later and run a native rebuild (`npx expo prebuild --clean` or an EAS build) after upgrading.

## [3.6.4] - 2026-10-26

- Raised the `rn-linkrunner` peer dependency to `^3.4.1`, which bundles native iOS SDK LinkrunnerKit 4.3.1. Fixes an `EXC_BAD_ACCESS (KERN_INVALID_ADDRESS)` crash at app launch on iOS, in frames like `DeviceData`, `getAttributionToken`, `setUserData` and `makeRequestWithRetry`, that could happen when `init`, `setUserData`, `trackEvent` and other calls ran at the same time. No API changes. Android SDK stays on 4.4.0. Update `rn-linkrunner` to 3.4.1 or later and run a native rebuild (`npx expo prebuild --clean` or an EAS build) after upgrading.

## [3.6.3] - 2026-10-24

- Raised the `rn-linkrunner` peer dependency to `^3.4.0`, which bundles native Android SDK 4.4.0. Android device data now includes `device_model` (`Build.MODEL`, for example `SM-M315F`), so Device Model is filled for Android users on the dashboard and in ad network postbacks. `device_name` is unchanged. No API changes. iOS SDK stays on 4.3.0. Run a native rebuild (`npx expo prebuild` or an EAS build) after upgrading.

## [3.6.2] - 2026-10-21

- Raised the `rn-linkrunner` peer dependency to `^3.3.2`, which bundles native Android SDK 4.3.2. Fixes a launch crash (`NoSuchMethodException: androidx.work.impl.WorkDatabase_Impl.<init>`) in Android release builds shrunk by R8 on Android Gradle Plugin 9, for example Expo 58 release builds where shrinking is on by default. With only that crash patched, `init`, `signup`, `trackEvent`, `capturePayment` and the other queued calls were never sent. The native SDK's consumer ProGuard rules now keep the constructors WorkManager creates by reflection, so apps need no rule of their own. No API changes. iOS SDK stays on 4.3.0. Run a native rebuild (`npx expo prebuild` or an EAS build) after upgrading.

## [3.6.1] - 2026-10-19

- Raised the `rn-linkrunner` peer dependency to `^3.3.1`. On Android, `init`, `signup`, `setUserData` and `setCustomerUserId` no longer run Keystore encryption or blocking disk writes on the main thread, which could freeze the app and cause ANRs on slow devices. A normal app launch now does no Keystore write, and the WebView user agent is cached so it is not rebuilt on every cold start. No API changes. It bundles native Android SDK 4.3.1 and iOS SDK 4.3.0. Run a native rebuild (`npx expo prebuild` or an EAS build) after upgrading.

## [3.6.0] - 2026-10-12

- Raised the `rn-linkrunner` peer dependency to `^3.3.0`. In that release `setUserData` no longer needs a customer user id, so it can be called right after `init` with only analytics ids (for example `mixpanel_distinct_id`, `amplitude_device_id`, `posthog_distinct_id`), and Linkrunner sets its attribution properties on those tools' profiles. `signup` still requires `id`. It bundles native Android SDK 4.3.0 and iOS SDK 4.3.0. Run a native rebuild (`npx expo prebuild` or an EAS build) after upgrading.

## [3.5.1] - 2026-10-10

- Raised the `rn-linkrunner` peer dependency to `^3.2.1`. In `rn-linkrunner` 3.2.0, `getAttributionData()` returned no `gaid` or `idfa` on Android. 3.2.1 fixes that, and both keys are now `null` when unavailable on Android and iOS. Run a native rebuild (`npx expo prebuild` or an EAS build) after upgrading.

## [3.5.0] - 2026-10-09

- Raised the `rn-linkrunner` peer dependency to `^3.2.0`. That release returns `gaid` and `idfa` from `getAttributionData()`: the advertising identifiers Linkrunner recorded the install with, or null when unavailable. It bundles native Android SDK 4.2.0 and iOS SDK 4.2.0. Run a native rebuild (`npx expo prebuild` or an EAS build) after upgrading.

## [3.4.1] - 2026-10-06

- Fixed 3.4.0 being published without its compiled `build/` folder, which made `expo prebuild` and EAS builds fail with `PluginError: Failed to resolve plugin for module "expo-linkrunner"`. Please upgrade from 3.4.0.
- Added the `src/index.ts` entry that `main` (`build/index.js`) points to. It was only on an unmerged branch.
- `npm publish` now always cleans and rebuilds first, and fails if `build/index.js` is missing.
- Stopped publishing the local `.claude/` folder.

## [3.4.0] - 2026-10-04

- Raised the `rn-linkrunner` peer dependency to `^3.1.1`. That release bundles native Android SDK 4.1.1, where `enablePIIHashing(true)` actually hashes `name`, `email` and `phone` on Android (before, they were sent in plain text while iOS sent SHA-256 hashes). The old `^2.6.0` range also excluded every 3.x release.

## [3.3.0] - 2025-12-17

- Upgraded `rn-linkrunner` version to support apple search ads attribution.

## [3.2.1] - 2025-09-25

### Added
- Added `disableIdfa` configuration to the iOS plugin. When enabled, `NSUserTracking` is not added to the `Info.plist`, ensuring IDFA is not collected.

### Removed
- Removed `expo-tracking-transparency` from dependencies.
