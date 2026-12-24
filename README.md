# Dual Audio Bridge — Official Releases (v2.3.0)

This repository hosts official compiled binaries and release metadata for **Dual Audio Bridge**.

## Downloads

- **Windows Studio Console Installer v2.3.0 (Windows 10/11 x64):**
  [DualAudioBridge_Setup.exe](https://github.com/Ritodeep01/DualAudioBridge-Releases/releases/download/v2.3.0/DualAudioBridge_Setup.exe)
  - SHA-256: `0520649FAFDE46D0E20FE90B31ADDCD1DEFA0C183D396944E79B743E142F046C`
- **Android Companion APK v2.3.0 (Android 10+ / API 29+):**
  [DualAudioBridge-Android.apk](https://github.com/Ritodeep01/DualAudioBridge-Releases/releases/download/v2.3.0/DualAudioBridge-Android.apk)
  - SHA-256: `6624617AE708B3DCF32D7F22CB21CBB150349CD7BCE074036E7F438B45E921F6`

## Release Highlights (v2.3.0)
- **Automatic Windows Playback Device Switching & Restore**: Saves your current default speaker, switches to `Steam Streaming Speakers` cleanly on launch/stream start (no admin required), and restores your original speaker automatically on close or exit.
- **Zero-Popup Tutorial & Guide Menu** built into the Windows Desktop Console, Android Companion App, and official website.
- Real-time 48 kHz stereo PCM audio mixing over local Wi-Fi with AES-256-GCM encryption and certificate-pinned TLS QR pairing.
- **PC Hub**, **Phone Hub**, **Full-Duplex**, and direct **Phone-to-Phone Host / Sender** operating modes.
- Automatic sender-speaker muting with volume restore on disconnect.
- Adaptive jitter buffering presets (`30 ms`, `70 ms`, `120 ms`, `200 ms`).

## Memory & Resource Transparency (Measured 2026-12-24 on v2.3.0)

| Platform | State | Measured RAM | Breakdown |
| :--- | :--- | :--- | :--- |
| **Windows 11 (x64)** | Background (Tray) | **114.07 MB** Working Set (`74.38 MB` Private) | UI `101.50 MB` WS + C++ Engine `12.57 MB` WS |
| **Windows 11 (x64)** | Foreground (Open) | **115.67 MB** Working Set (`74.52 MB` Private) | UI `103.10 MB` WS + C++ Engine `12.57 MB` WS |
| **Android 17** | Background Service (`procState=4`) | **51.26 MB** PSS (`52,486 KB`) | Java `8.91 MB` + Native `14.07 MB` + Graphics `0.91 MB` |
| **Android 17** | Foreground UI (`procState=2`) | **95.15 MB** PSS (`97,436 KB`) | Java `8.21 MB` + Native `12.89 MB` + Graphics `43.36 MB` |

## Quick Start

1. Connect your Windows PC and Android phone(s) to the same local Wi-Fi network.
2. Install **Dual Audio Bridge** on Windows (`DualAudioBridge_Setup.exe`) or open **Host Phone** on an Android device.
3. Install `DualAudioBridge-Android.apk` on Android and scan the pairing QR code to connect.
