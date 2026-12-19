# DLS Bot v2 (Android, Kotlin)

Clean rebuild of your Android `AccessibilityService` bot targeting **Dream League Soccer (DLS)** on Android 11+ (API 30).

## Key Improvements Over v1
- **Radar-based tracking (`Vision.kt`)**: Reads the bottom-center minimap instead of fragile 3D pitch detection, downscaling frames in memory (`360 px` wide) for low latency.
- **Black-frame rejection**: Drops dark/glitched frames (`MIN_FRAME_LUMA`) so transitions don't trigger bogus taps.
- **Possession hysteresis (`Detector.kt`)**: Smooths `ATTACK` / `DEFEND` / `LOOSE_BALL` over multiple frames to stop flickering.
- **Joystick smoothing & cooldowns (`Policy.kt`)**: Uses an `18°` angle deadzone and `140 ms` minimum stick update interval to eliminate circular jitter, plus `1.45 s` cooldown on `C` (switch player) and `550 ms` on attack actions.
- **Build-ready GitHub Actions**: Uses Gradle 8.7, AGP 8.5.2, Kotlin 1.9.24, JDK 17.

## How to Build (No PC Needed)
1. Unzip `DlsBot-v2.zip`.
2. Upload the contents (keeping `.github/workflows/build.yml`) to a GitHub repository.
3. Open the **Actions** tab and run **Build APK**.
4. Download the `DlsBot-v2-apk` artifact and install `app-debug.apk`.

## Tuning
All normalized screen coordinates (joystick, A/B/C buttons, radar crop, play tag) and cooldowns live in `app/src/main/java/com/example/dlsbot/Config.kt`.
