# SONET Ludo - Flutter Release Project (Android 16 Compatible)

A complete, production-ready Flutter cross-platform Ludo application featuring smart AI heuristic bots, pass & play local multiplayer (2 to 4 players), high-precision custom painter board, audio feedback, Android 16 target SDK (API 36), and a ready-to-run GitHub Actions CI build workflow.

## 🚀 How to Build the APK using GitHub Actions

1. Create a new repository on GitHub (e.g., `sonet-ludo`).
2. Extract this ZIP archive into your repository.
3. Commit and push to `main` branch:
   ```bash
   git init
   git add .
   git commit -m "Initial commit of complete SONET Ludo Flutter project"
   git branch -M main
   git remote add origin https://github.com/<your-username>/sonet-ludo.git
   git push -u origin main
   ```
4. GitHub Actions will automatically trigger the workflow defined in `.github/workflows/build-apk.yml`.
5. Once the build completes (~2-3 minutes), download your signed/release APK directly from the **Actions > Artifacts** tab!

---

## 💻 How to Build Locally

### Prerequisites
- Flutter SDK (>= 3.16.0 or 3.29.x)
- Android SDK 36 (Android 16)
- Java JDK 17

### Build Commands:
```bash
# 1. Fetch dependencies
flutter pub get

# 2. Run on connected Android device / emulator
flutter run

# 3. Build optimized Release APK targeting Android 16
flutter build apk --release --target-platform android-arm,android-arm64,android-x64
```
The output APK will be located at:
`build/app/outputs/flutter-apk/app-release.apk`

---

## 🛠 Project Architecture & Structure

```text
├── .github/workflows/
│   └── build-apk.yml               # GitHub Actions Android release CI workflow
├── android/
│   ├── app/
│   │   ├── build.gradle            # Configured for compileSdk 36, targetSdk 36 (Android 16)
│   │   ├── proguard-rules.pro      # Optimization & shrinking rules
│   │   └── src/main/
│   │       ├── AndroidManifest.xml # Full permissions & portrait display config
│   │       └── kotlin/...          # Native MainActivity entry point
│   ├── build.gradle                # Root Gradle configuration
│   └── settings.gradle             # Flutter plugin loader
├── lib/
│   ├── constants/                  # Board tracks, coordinates, star safe squares, theme colors
│   ├── engine/                     # Full Ludo game rulebook engine, 3-consecutive-sixes rule, AI bot decision tree
│   ├── models/                     # Player, Token, GameState, and MoveLog data models
│   ├── screens/                    # Splash, Game Mode Selector, Interactive Match Screen, Settings
│   ├── widgets/                    # CustomPainter 15x15 board, animated 3D tokens, rolling dice
│   └── main.dart                   # Application entry point & theme
└── pubspec.yaml                    # Flutter dependencies and assets declaration
```
