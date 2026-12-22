# Dual Audio Bridge — Official Releases (v2.3.0)

This repository hosts official compiled binaries and release metadata for **Dual Audio Bridge**.

## Downloads

- **Windows Studio Console Installer v2.3.0 (Windows 10/11 x64):**
  [DualAudioBridge_Setup.exe](https://github.com/Ritodeep01/DualAudioBridge-Releases/releases/download/v2.3.0/DualAudioBridge_Setup.exe)
  - SHA-256: `9463DB5387E5E64112B352EDCAF6DB6216F8711A354A58A1A8D59EB0309C0370`
- **Android Companion APK v2.3.0 (Android 10+ / API 29+):**
  [DualAudioBridge-Android.apk](https://github.com/Ritodeep01/DualAudioBridge-Releases/releases/download/v2.3.0/DualAudioBridge-Android.apk)
  - SHA-256: `5B78CCBD2396DE87FBA781890AF78355B2D37A28E6F58509CBE051B4BF2791AB`

## Release Highlights (v2.3.0)
- **Remote Internet Streaming ("Room Code")**: Connect Windows ↔ Android, Android ↔ Android, or PC ↔ PC over Wi-Fi or 4G/5G cellular data (Jio, Airtel, Vi, BSNL) with a 6-digit Room Code, Opus/ADPCM compression (~30–45 MB/hr), and adaptive 60–250 ms remote jitter.
- **Automatic Windows Playback Device Switching & Restore**: Saves your current default speaker, switches to `Steam Streaming Speakers` cleanly on launch/stream start (no admin required), and restores your original speaker automatically on close or exit.
- **Zero-Popup Tutorial & Guide Menu** built into the Windows Desktop Console, Android Companion App, and official website.

- Real-time 48 kHz stereo PCM audio mixing over local Wi-Fi with AES-256-GCM encryption and certificate-pinned TLS QR pairing.
- **PC Hub**, **Phone Hub**, **Full-Duplex**, and direct **Phone-to-Phone Host / Sender** operating modes.
- Automatic sender-speaker muting with volume restore on disconnect.
- Adaptive jitter buffering presets (`30 ms`, `70 ms`, `120 ms`, `200 ms`).

## Quick Start

1. Connect your Windows PC and Android phone(s) to the same local Wi-Fi network.
2. Install **Dual Audio Bridge** on Windows (`DualAudioBridge_Setup.exe`) or open **Host Phone** on an Android device.
3. Install `DualAudioBridge-Android.apk` on Android and scan the pairing QR code to connect.
