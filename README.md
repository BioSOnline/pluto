# 🪐 Pluto — Hi-Fi Audio Note Workstation

[![Flutter](https://img.shields.io/badge/Flutter-3.10%2B-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.10%2B-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![Firebase](https://img.shields.io/badge/Firebase-Auth%20%7C%20Firestore-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com)
[![Platform](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20Web%20%7C%20Desktop-4CAF50)](https://flutter.dev/multi-platform)
[![Tests](https://img.shields.io/badge/Tests-Passing%20(7%2F7)-brightgreen)](#testing)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> **Pluto** is a cross-platform Flutter audio note-taking workstation for recording, organizing, and syncing voice notes offline-first with a studio dark aesthetic.

## Highlights

- **Studio Audio Capture:** 48 kHz stereo Opus recording (`record`) with continuous input metering and platform-specific adapters (`Android`, `iOS`, `Web`, `Windows`, `macOS`, `Linux`).
- **Zero-Latency Playback & Waveform:** Optimistic `just_audio` playback controls, pitch-preserved speed cycling (`1.0x`, `1.25x`, `1.5x`, `2.0x`), and a 60/120 FPS `CustomPainter` scrubbable waveform.
- **Offline-First + Cloud Sync:** Sub-millisecond local persistence with `hive_flutter` and automatic bi-directional sync with `cloud_firestore` when online, plus Google Sign-In and guest account merging.
- **Organization & Safety:** Color-coded categories, debounced search, 30-day soft-delete trash bin, and user-scoped Firestore rules in an Obsidian Carbon (`#0C0E14`) and Studio Vermilion (`#FF5238`) theme.

## Project Structure

```text
pluto/
├── android/ ios/ web/ windows/ macos/ linux/
├── docs/PRD.md
├── test/
│   ├── unit_and_component_test.dart
│   └── widget_test.dart
└── lib/
    ├── main.dart
    ├── firebase_options.dart
    ├── app_shell/pluto_home_shell.dart
    ├── core/                  # Design tokens, formatters, AudioWaveform/CategoryPill/SyncPill
    ├── features/              # auth, categories, notes, profile, recorder, trash
    └── pluto_*.dart           # Audio service, controller, Hive store, Firestore sync & auth
```

## Tech Stack

| Component | Package | Role |
|---|---|---|
| **Framework & State** | Flutter (Dart `^3.10.8`), `flutter_riverpod` | Cross-platform UI & dependency injection |
| **Audio** | `record`, `just_audio` | 48 kHz Opus capture & pitch-preserved playback |
| **Storage & Sync** | `hive_flutter`, `cloud_firestore`, `connectivity_plus` | Offline local DB & cloud replication |
| **Auth** | `firebase_auth`, `google_sign_in`, `sign_in_with_apple` | Federated & guest-to-account sign-in |

## Getting Started

Requires Flutter/Dart (`^3.10.8`) and the toolchain for your target platform (Android SDK/NDK, Xcode for iOS/macOS, Visual Studio C++ on Windows, GTK dev tools on Linux, or Chrome for Web).

```bash
git clone https://github.com/BioSOnline/pluto.git
cd pluto
flutter pub get

# Run on your target platform (chrome | android | windows | macos | linux)
flutter run -d chrome
```

## Testing

Covers `AudioNote` and `Category` serialization, optimistic `PlutoAppController` playback/scrubbing, and widget rendering:

```bash
dart analyze lib
flutter test
```

## License & Author

Licensed under the [MIT License](LICENSE).  
Built by **Adnan Irfan** ([@BioSOnline](https://github.com/BioSOnline)).
