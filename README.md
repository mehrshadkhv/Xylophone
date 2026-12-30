[English](README.md) | [فارسی](README.fa.md)

# Xylophone

A lightweight Flutter xylophone app with seven color-coded keys and bundled `.wav` notes. Tap any bar to play a note—works completely offline on Android, iOS, and Web.

[![Flutter](https://img.shields.io/badge/Flutter-3.50.0-02569B?style=flat&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-%3E%3D3.4.4-0175C2?style=flat&logo=dart&logoColor=white)](https://dart.dev)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS%20%7C%20Web-2EA44F?style=flat)](#getting-started)
[![Version](https://img.shields.io/badge/Version-1.0.1-informational?style=flat)](pubspec.yaml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat)](LICENSE)
[![Cafe Bazaar](https://img.shields.io/badge/Cafe%20Bazaar-Download-4CAF50?style=flat&logo=android&logoColor=white)](https://cafebazaar.ir/app/com.mehrshadkhv.xylophone)

## Download & Install

The Android release is published on Cafe Bazaar and can be installed directly on your device:

[![Get it on Cafe Bazaar](https://img.shields.io/badge/Get%20it%20on-Cafe%20Bazaar-4CAF50?style=for-the-badge&logo=android&logoColor=white)](https://cafebazaar.ir/app/com.mehrshadkhv.xylophone)

Direct link: [https://cafebazaar.ir/app/com.mehrshadkhv.xylophone](https://cafebazaar.ir/app/com.mehrshadkhv.xylophone)

## Screenshots

| App Icon | Splash Screen | Main Screen |
| :---: | :---: | :---: |
| <img src="screenshots/logo.png" width="200" alt="App Icon" /> | <img src="screenshots/splash_screen.png" width="200" alt="Splash Screen" /> | <img src="screenshots/main_screen.png" width="200" alt="Main Screen" /> |

## Key Features

- **Seven-note xylophone layout:** Full-width, rounded, color-coded keys (`red` through `purple`) stacked across the screen inside a `SafeArea` on a dark background.
- **Overlapping playback:** Each tap triggers an independent `AudioPlayer` instance, so pressing keys quickly lets notes ring together instead of cutting off the previous sound.
- **Fully offline audio:** All seven notes (`note1.wav`–`note7.wav`) are bundled directly in `assets/`, requiring no network access.
- **Distraction-free UI:** Single-screen design with no menus or clutter, making it practical for kids, beginners, and quick casual play.
- **Cross-platform ready:** Configured for Android, iOS, and Web targets.

## Tech Stack & Architecture

Because the app is a focused single-screen instrument with no persistent state, it intentionally keeps the codebase minimal—no external state management library is required. The entire UI lives in `lib/main.dart` inside a single `StatelessWidget` (`XylophoneApp`), using a helper method (`soundId`) to build each `Expanded` key button and `playSound` to play the corresponding local WAV asset.

### Project Structure

```text
Xylophone/
├── assets/
│   ├── note1.wav
│   ├── note2.wav
│   ├── note3.wav
│   ├── note4.wav
│   ├── note5.wav
│   ├── note6.wav
│   └── note7.wav
├── lib/
│   └── main.dart
├── screenshots/
│   ├── logo.png
│   ├── splash_screen.png
│   └── main_screen.png
├── android/
├── ios/
├── web/
├── analysis_options.yaml
├── pubspec.yaml
└── LICENSE
```

### Dependencies & Tooling

- **Flutter & Dart:** Tested with Flutter `3.50.0` (Dart SDK constraint `>=3.4.4 <4.0.0`)
- **[`audioplayers`](https://pub.dev/packages/audioplayers) (`^6.8.1`):** Plays bundled `.wav` files via `AssetSource`
- **[`material_ui`](https://pub.dev/packages/material_ui):** Provides Material UI widgets and styling
- **[`cupertino_icons`](https://pub.dev/packages/cupertino_icons) (`^1.0.6`):** Cupertino icon set
- **[`flutter_lints`](https://pub.dev/packages/flutter_lints) (`^3.0.0`, dev):** Recommended Dart and Flutter lint rules
- **Android Build Toolchain:** Gradle `9.5.0`, Android Gradle Plugin `9.3.1`, Kotlin Gradle Plugin `2.4.20`, Java 17 target

## Getting Started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) (`3.50.0` or compatible with Dart `>=3.4.4 <4.0.0`)
- Android Studio (with Android SDK & JDK 17+) or Xcode (for iOS)

### Installation & Running Locally

1. Clone the repository:

```bash
git clone https://github.com/mehrshadkhv/Xylophone.git
cd Xylophone
```

2. Install dependencies:

```bash
flutter pub get
```

3. Run the app on a connected device or emulator:

```bash
flutter run
```

4. *(Optional)* Build an Android APK:

```bash
flutter build apk --release
```

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
