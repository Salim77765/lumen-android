# Lumen Android

Capacitor wrapper that runs the Lumen web app (https://lumenxyz.vercel.app) inside a native Android WebView.

## Setup

1. Install **Android Studio** (includes the Android SDK + emulator).
2. Open the `android/` folder in Android Studio, let Gradle sync, then run on an emulator or device.

## Commands

```bash
npm run sync   # copy web assets + sync plugins into android/
npm run open   # open the android project in Android Studio
```

## Config

- `capacitor.config.json` → `server.url` is the deployed site the app loads. Point it at `http://<your-pc-ip>:8080` for local dev testing (and set `cleartext: true`).
- `appId` / `appName` control the package name and launcher label.

## Roadmap

- JS bridge (`addJavascriptInterface`) to inject into embed players for real play/pause/seek sync in Watch Together rooms.
