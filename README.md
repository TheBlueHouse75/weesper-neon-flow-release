# Weesper Neon Flow - Public Releases

This repository hosts **public releases and automatic updates** for [Weesper Neon Flow](https://weesperneonflow.ai/), a powerful dictation and text insertion application for macOS and Windows.

> **Note:** This is a **releases-only** repository. The source code is maintained in a private repository.

---

## 📥 Download Latest Version

Visit the [Releases page](https://github.com/TheBlueHouse75/weesper-neon-flow-release/releases) to download the latest version:

- **macOS** (Universal - Intel & Apple Silicon): `Weesper-Neon-Flow-{version}-macOS-universal.dmg`
  - Example: `Weesper-Neon-Flow-1.2.4-macOS-universal.dmg`
- **Windows** (x64): `Weesper-Neon-Flow-{version}-Windows-x64.msi`
  - Example: `Weesper-Neon-Flow-1.2.4-Windows-x64.msi`

---

## 🚀 About Weesper Neon Flow

Weesper Neon Flow is a lightweight dictation utility that allows you to:

- **Record audio** with a hotkey (hold to speak, release to transcribe)
- **Transcribe offline** using whisper.cpp with Metal/ANE acceleration on Apple Silicon
- **Auto-insert text** at your cursor position in any application

### Key Features

- ⚡ **Offline-first**: Transcription runs locally on your device
- 🎯 **Universal hotkey**: Works in any application
- 🌍 **Multi-language support**: Supports 50+ languages
- 🔒 **Privacy-focused**: Your audio never leaves your device (offline mode)
- 🎨 **Native UI**: Beautiful, platform-native interface

---

## 🔄 Automatic Updates

Weesper Neon Flow includes a built-in auto-updater powered by Tauri. The app checks for updates on startup and notifies you when a new version is available.

The updater uses the `latest.json` manifest hosted in this repository's releases.

---

## 📋 System Requirements

### macOS
- macOS 11.0 (Big Sur) or later
- Universal binary (Intel and Apple Silicon)

### Windows
- Windows 10 or Windows 11 (64-bit)
- WebView2 Runtime (auto-installed if missing)

---

## 📄 License

Weesper Neon Flow is proprietary software.  
Copyright © 2025 Weesper Neon Flow. All rights reserved.

---

## 🐛 Bug Reports & Support

For bug reports, feature requests, or support:
- Visit [weesperneonflow.ai](https://weesperneonflow.ai/)
- Email: support@weesperneonflow.ai

---

## 🔐 Security

This repository is configured for public access to enable automatic updates. All releases are:

- ✅ **Code-signed** with Apple Developer ID and Microsoft Authenticode
- ✅ **Notarized** by Apple (macOS builds)
- ✅ **Cryptographically signed** for Tauri updater verification

---

## ℹ️ Why This Repository Exists

This repository separates public releases from the private source code repository. This approach:

- ✅ Enables automatic updates for all users without authentication
- ✅ Provides public download links for new users
- ✅ Maintains source code privacy
- ✅ Follows industry best practices (used by VS Code, 1Password, and others)

---

**Built with ❤️ using [Tauri](https://tauri.app/) and Rust**
