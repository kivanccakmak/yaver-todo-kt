# yaver-todo-kt

A local-only todo app in native Android / Kotlin. Same UX as
[yaver-todo-rn](https://github.com/kivanccakmak/yaver-todo-rn), deliberately.

**Why native matters here:** Hermes cannot touch this app. There is no bundle to
swap — Kotlin compiles to a real APK. So this is the app that proves Yaver's
`native-webrtc` path: build on a host, run on a device/emulator, stream the
screen to your phone over H.264, send taps back.

## Why this repo exists

It is a deliberately boring todo app. That is the point.

Yaver's claim is that you can watch your app run on your phone while an AI
agent edits it on your machine. Proving that needs a control: **the same app,
built five ways**, so that when the loop feels different across stacks you know
it's the *transport* that differs, not the app.

| Repo | Stack | How Yaver reaches it |
|---|---|---|
| [yaver-todo-rn](https://github.com/kivanccakmak/yaver-todo-rn) | Expo / React Native | **Hermes** — agent compiles an HBC bundle, the Yaver container swaps it in-place |
| [yaver-todo-kt](https://github.com/kivanccakmak/yaver-todo-kt) | Native Android (Kotlin) | **native-webrtc** — runs on a remote device/emulator, H.264 streamed to the phone |
| [yaver-todo-swift](https://github.com/kivanccakmak/yaver-todo-swift) | Native iOS (SwiftUI) | **native-webrtc** — same, macOS build host only |
| [yaver-todo-flutter](https://github.com/kivanccakmak/yaver-todo-flutter) | Flutter / Dart | **native-webrtc** — Hermes has no Dart equivalent |
| [yaver-todo-web](https://github.com/kivanccakmak/yaver-todo-web) | Next.js | **dev server** — HMR through the tunnelled dev server |

Hermes is React-Native-only. Native and Flutter apps can never be loaded into
the Yaver container, so they take the streaming path instead: the app runs on a
build host, the phone becomes a viewer, and taps travel back. Four transports,
one app — the honest comparison.

**Local-only.** No backend, no accounts, no network calls, no analytics. State
lives on the device and dies with the app. This is not a starter template and
not a product; it is a fixture for validating Yaver.

Main repo: **[kivanccakmak/yaver.io](https://github.com/kivanccakmak/yaver.io)**

## Feedback

**There is no native Kotlin feedback SDK.** Not "not wired yet" — it does not
exist. `sdk/feedback/` ships React Native, Web, Flutter and Unity only.

Feedback for this app comes from **the Yaver viewer**, not from inside the app:
while you're streaming the session, the viewer's feedback button fires
`launch-feedback` over the session's data channel. You get the same loop
without the app carrying an SDK at all.

## Build

```bash
./gradlew assembleDebug
# -> app/build/outputs/apk/debug/app-debug.apk
```

Gradle wrapper is committed, deps are pinned.

## Status

Builds clean. Storage is **in-memory** — todos do not survive a restart yet.
