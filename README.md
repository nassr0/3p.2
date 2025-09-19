# 3P Android (WebView Wrapper for https://3p.org.ly)

A lightweight Kotlin Android app that wraps your website in a secure, modern WebView.

## Features
- Splash screen (Android 12+ ready), Material theme, dark mode support
- Pull-to-refresh
- File uploads (camera/gallery), downloads via DownloadManager
- Geolocation prompt support
- External links (tel:, mailto:, maps, social) open in the proper apps
- Offline/error screen with Retry
- Back navigation inside WebView
- Deep links for `https://3p.org.ly`

## How to open
1. Open Android Studio (Jellyfish or later).
2. **File → Open...** and select this folder `ThreePWebApp`.
3. Let Gradle sync. Then **Run** on your device.

## Change package/app name
- Package: `org.threep.app` (safe because domains cannot start with a digit).
- App label: see `app/src/main/AndroidManifest.xml` (`android:label`).

## Signing & Release
- Generate a keystore: **Build → Generate Signed Bundle/APK...**
- Use `release` buildType (ProGuard/R8 enabled).

## Notes
- If your site uses advanced uploads (camera/mic), ensure relevant permissions are supported server-side as well.
- To whitelist additional internal subdomains, edit `handleUrlExternallyIfNeeded` in `MainActivity.kt`.