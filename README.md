# Millionaire Arjun Trader

Android WebView wrapper for the game's offline HTML entry page.

## Game source

Put the original `Millionaire Arjun Trader.html` file in the repository root. The
Gradle `bundleGameHtml` task copies it to `app/src/main/assets/index.html` before
building; builds stop with a clear error if the source file is missing.

## Build

Requires JDK 17, Android SDK Platform 35, and Gradle 8.7:

```sh
gradle assembleDebug
```

The installable debug APK is written to
`app/build/outputs/apk/debug/app-debug.apk`. The **Build APK** GitHub Actions
workflow builds it on pushes and manual dispatch, then uploads it as the
`ArjunTrader-APK` artifact.

The app is locked to landscape, uses immersive full-screen mode, and enables
hardware-accelerated WebView rendering. Internet access is enabled for the
game's externally hosted chart and 3D libraries; market data and orders remain
simulated in the game.
