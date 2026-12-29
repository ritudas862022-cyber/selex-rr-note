# SELEX_HAND_NOTE — Android Kotlin WebView Project

Android Studio Kotlin project wrapping the local web app in `app/src/main/assets/index.html` using `WebViewAssetLoader` (`https://appassets.androidplatform.net/assets/index.html`) with full offline support, persistent `localStorage`/`IndexedDB`, edge-to-edge UI, optional Google AdMob (Banner, Interstitial, Rewarded), and release signing configured via environment variables.

## Project Configuration (`Config.kt`)

Edit `app/src/main/java/com/example/Config.kt` (central configuration file):
- `APP_NAME = "SELEX_HAND_NOTE"` (keep synced with `app_name` in `app/src/main/res/values/strings.xml` and `rootProject.name` in `settings.gradle.kts`)
- `START_PAGE = "index.html"`
- `ADMOB_BANNER_ID`, `ADMOB_INTERSTITIAL_ID`, `ADMOB_REWARDED_ID` (leave `""` to completely disable that format; replace with real Ad Unit IDs and update `admobAppId` in `app/build.gradle.kts`)
- `INTERSTITIAL_INTERVAL_SECONDS = 180L`
- Permission flags: `ENABLE_CAMERA`, `ENABLE_LOCATION`, `ENABLE_MEDIA_IMAGES` (all `false` by default — `index.html` requires no sensitive Android permissions)

## Permissions Analysis

Analysis of `app/src/main/assets/index.html` showed it uses only:
- `localStorage` / `sessionStorage` (key: `rr_exam`)
- `navigator.clipboard.writeText(...)`
- Browser History API (`pushState` / `replaceState` / `onpopstate`)

No camera, microphone, location, Bluetooth, NFC, or storage permissions are required. `AndroidManifest.xml` declares only `INTERNET` and `ACCESS_NETWORK_STATE`.

## Rewarded Ad JavaScript API

When `Config.ADMOB_REWARDED_ID` is configured:
- `window.AndroidBridge.isRewardedAdEnabled()` -> `boolean`
- `window.AndroidBridge.isRewardedAdReady()` -> `boolean`
- `window.AndroidBridge.showRewardedAd()` -> shows the ad (local app origin only)

Result is dispatched via DOM event `androidRewardedAdResult` (and optional `window.onAndroidRewardedAdResult(detail)`):
```js
window.addEventListener('androidRewardedAdResult', (e) => {
  // e.detail = { status, rewardType, rewardAmount }
  // status === 'rewarded' ONLY when the user completed the ad.
  // status === 'dismissed' if closed early.
  if (e.detail.status === 'rewarded') {
    // Grant reward in your web app
  }
});
```

## Build Commands & Release Signing

Release signing in `app/build.gradle.kts` reads:
- Keystore path: `KEYSTORE_PATH` env var (defaults to `my-upload-key.jks` at project root)
- Key alias: `upload`
- Passwords: `STORE_PASSWORD` and `KEY_PASSWORD` env vars (never hard-coded in source or committed to Git)

```bash
# Debug APK
./gradlew assembleDebug

# Signed Release APK
export KEYSTORE_PATH="$PWD/my-upload-key.jks"
export STORE_PASSWORD="<your_store_password>"
export KEY_PASSWORD="<your_key_password>"
./gradlew assembleRelease

# Signed Release App Bundle (Google Play .aab)
./gradlew bundleRelease
```

Outputs:
- Release APK: `app/build/outputs/apk/release/app-release.apk`
- Release AAB: `app/build/outputs/bundle/release/app-release.aab`
- Debug APK: `app/build/outputs/apk/debug/app-debug.apk`
