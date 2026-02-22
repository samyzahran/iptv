
# Sami Zahran IPTV – Android (Dark UI)

An Android IPTV player (Dark UI) supporting **M3U/M3U8** playlists and **Xtream Codes** logins, built with **Kotlin** and **ExoPlayer (Media3)**.

> **Legal:** Play only content you own the rights to or that is legally licensed. This app does not bypass DRM.

## Features
- Import M3U/M3U8 (URL)
- Xtream Codes login (host, username, password)
- HLS playback with ExoPlayer (Media3)
- Dark UI, simple channel list, quick zap

## Build locally
1. Open in **Android Studio Flamingo+** (or newer) and let it sync Gradle.
2. Run: **Build > Build APK(s)** → find `app/build/outputs/apk/debug/app-debug.apk`.

## GitHub Actions CI
- On every push to `main`, a **Debug APK** is built and uploaded as a workflow **artifact**.
- When you push a tag starting with `v` (e.g. `v1.0.0`), a **GitHub Release** is created and the APK is attached.

### Trigger a release
```bash
# from project root
git tag v1.0.0
git push origin v1.0.0
```

You’ll then get a public download link under **Releases**.

## Folder layout
```
app/
  src/main/
    java/com/samizahran/iptv/... (Kotlin sources)
    res/layout/... (XML layouts)
    res/values/... (themes/colors)
```

## Notes
- Minimum SDK 24, Target SDK 34
- ExoPlayer (Media3) 1.4.1, OkHttp 4.12.0, Moshi 1.15.1, Coroutines 1.9.0

— Built for **Mr Samy**
