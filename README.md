# Indoor Scavenger Hunt

Family-friendly **Kotlin + Jetpack Compose** Android app: parents create emoji “tokens” and QR codes; kids scan codes to collect them, earn points, and view an inventory.

## Requirements

- [Android Studio](https://developer.android.com/studio) (latest stable recommended)
- JDK 17 (bundled with Android Studio as **jbr**)
- Android SDK 35

## Open & run

1. In Android Studio: **File → Open** → select this folder (`AndroidIndoorScavengerHunt`).
2. Let Gradle sync finish. If prompted, install missing SDK platforms or accept licenses.
3. Run on a **physical device** (recommended for camera QR scanning) or an emulator with camera support.

Build from terminal (set `JAVA_HOME` to your JDK 17, e.g. Android Studio’s **jbr**):

```bat
gradlew.bat assembleDebug
```

## Project layout

| Area | Path |
|------|------|
| App entry, theme | `app/src/main/java/.../MainActivity.kt`, `ui/theme/` |
| Navigation | `navigation/ScavengerNavHost.kt`, `navigation/Routes.kt` |
| Room DB | `data/` (`Token`, `CollectedToken`, DAOs, `AppDatabase`) |
| Repository | `repository/GameRepository.kt` |
| Screens + ViewModels | `ui/home`, `ui/parent`, `ui/kid`, `ui/qr`, `ui/scanner`, `ui/inventory` |
| QR generation (ZXing) | `util/QrEncoder.kt` |
| ML Kit analyzer | `util/BarcodeAnalyzer.kt` |

## QR payload format

Encoded in each QR:

```text
token:<token_id>
```

## Permissions

- **Camera** — requested at runtime when opening the scanner (Kid mode).

Personal Use only. Not for selling.

## Architecture

MVVM with **Room**, **repository** layer, **Navigation Compose**, and **ViewModels** scoped per destination via `viewModel(factory = …)`.
