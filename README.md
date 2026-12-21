# Dual Audio Bridge — Official Releases (Windows v2.2.0 / Android v2.1.0)

This repository hosts official compiled binaries and release metadata for **Dual Audio Bridge**.

## Downloads

- **Windows Studio Console Installer v2.2.0 (Windows 10/11 x64):**
  [DualAudioBridge_Setup.exe](https://github.com/Ritodeep01/DualAudioBridge-Releases/releases/download/v2.2.0/DualAudioBridge_Setup.exe)
  - SHA-256: `84F788924CF7E38C4C57A009E52F350B21D3BC556631E95C9FD467D1B7F2ACE2`
- **Android Companion APK v2.1.0 (Android 10+ / API 29+):**
  [DualAudioBridge-Android.apk](https://github.com/Ritodeep01/DualAudioBridge-Releases/releases/download/v2.2.0/DualAudioBridge-Android.apk)
  - SHA-256: `278A45E24D5A861072D9B729546641721EAEF8F15B7C1ED069B1170FA798E59A`

## Release Highlights (v2.2.0)
- **Automatic Windows Playback Device Switching & Restore**: Saves your current default speaker, switches to `Steam Streaming Speakers` cleanly on launch/stream start (no admin required), and restores your original speaker automatically on close or exit.
- **Zero-Popup Tutorial & Guide Menu** built into the Windows Desktop Console, Android Companion App, and official website

- Real-time 48 kHz stereo PCM audio mixing over local Wi-Fi with AES-256-GCM encryption and certificate-pinned TLS QR pairing.
- **PC Hub**, **Phone Hub**, **Full-Duplex**, and direct **Phone-to-Phone Host / Sender** operating modes.
- Automatic sender-speaker muting with volume restore on disconnect.
- Adaptive jitter buffering presets (`30 ms`, `70 ms`, `120 ms`, `200 ms`).

## Quick Start

1. Connect your Windows PC and Android phone(s) to the same local Wi-Fi network.
2. Install **Dual Audio Bridge** on Windows (`DualAudioBridge_Setup.exe`) or open **Host Phone** on an Android device.
3. Install `DualAudioBridge-Android.apk` on Android and scan the pairing QR code to connect.
