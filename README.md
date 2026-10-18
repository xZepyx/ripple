# Ripple

Android wrapper for https://zepyxunderscore.github.io/pages/ripple/

A thin WebView shell: loads the page, keeps navigation on the same host in-app,
opens everything else in the browser, and shows a retry screen when offline.

## Getting the APK

1. Push this folder to a GitHub repo (keep `.github/`).
2. Actions tab -> "Build APK" -> wait a few minutes.
3. Download the `Ripple-apk` artifact, unzip, install `app-release.apk`.

Or open it in Android Studio and use Build > Build APK(s).

The APK is debug-key signed, which is fine for sideloading.

## Changing the URL

`APP_URL` and `APP_HOST` at the top of
`app/src/main/java/io/github/zepyxunderscore/ripple/MainActivity.java`.

## Icon

`assets/icon-512.png` is the full-size icon. The adaptive icon is
`res/drawable/ic_launcher_foreground.xml` (vector) on the background colour in
`res/values/colors.xml`.
