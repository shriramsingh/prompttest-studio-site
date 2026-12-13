# PromptTest Studio 📱✨

[![Winget Package](https://img.shields.io/winget/v/ShriramSingh.PromptTestStudio?label=winget)](https://github.com/microsoft/winget-pkgs/tree/master/manifests/s/ShriramSingh/PromptTestStudio)

> **Official Visual Desktop IDE & Interactive Mobile QA Studio for [PromptTest](https://github.com/shriramsingh/prompttest-community)**

PromptTest Studio provides a visual, interactive desktop environment for building, inspecting, and running autonomous mobile tests with plain English.

---

## ⚡ Features

- 📱 **Interactive Live Phone Canvas:** Direct ADB screen mirroring with interactive coordinate tapping and hover highlights.
- 🎯 **Visual Element Inspector:** Hover over native Android buttons, inputs, and text to view resource IDs, bounds, and hierarchy attributes.
- ✨ **Click-to-Prompt Test Generator:** Click any element on screen to automatically generate `Tap "..."`, `Type "..."`, or `Assert "..."` test steps.
- 📍 **Pre-Flight Screen Alignment:** Automatically matches active device mirror screen with spec steps to provide 1-click execution from the active screen (`Run from Step X`).
- ✍️ **Native Code Editor with Autocomplete:** Zero-latency editor featuring real-time syntax highlighting, line numbers, and intelligent auto-suggestions for UI elements, `If ... End` blocks, `Loop`, `Optional`, and `(continue on fail)`.
- 🔍 **Searchable Spec Picker & Session Memory:** Instant substring filter across test specs with persistent active spec memory across reloads and app restarts.
- ⌨️ **Global Command Palette (`Ctrl+K` / `Cmd+K`):** Keyboard-driven quick-open across test suites, environments, and quick studio actions.
- 🔐 **Multi-Environment Profiles & Secrets Vault:** Switch between Dev, Staging, and Production profiles with encrypted parameter interpolation (`{{VAR}}`).
- 📊 **Diagnostic Reports & 1-Click Bug Exporter:** Root-cause error triage, status filter chips (`All`, `Failures`, `Passed`, `Healed`), latency analytics, and 1-click Markdown bug export for Jira and Slack.
- 📥 **Standalone HTML Report Generator:** 1-click prominent HTML export in both the live execution feed and historical reports dashboard.
- ⏱️ **Real-Time Step Stream:** Live SSE connection streaming test step executions, durations, and pass/fail diagnostics.
- 🕹️ **Virtual Android Navigation Bar:** Hardware Back, Home, and Recents buttons directly in the desktop interface.
- 🔋 **Device Manager & Wake:** Auto-detects connected USB and Wi-Fi devices, with one-click wake & keyguard unlock.

---

## 🛠️ Quick Start (Development)

```bash
# 1. Install dependencies
npm install

# 2. Start development studio (boots in ~50ms)
npm run dev
```

The studio will be live on `http://localhost:5173`, automatically proxying requests to your local PromptTest engine on port `4040`.

### Licensing (offline)

Studio verifies commercial licenses locally with Ed25519 — no network call, works air-gapped.

```bash
npm run license:keygen   # one-time keypair: public key committed, private key written to scripts/.license-keys/ (gitignored)
npm run license:issue -- --customer "Acme Corp" --tier pro --days 365 --out acme.license.json
npm run license:check    # release gate — fails while the committed key is a placeholder
```

Paste the issued key into **Settings → License**. The verification *public* key is committed on
purpose (it is not a secret, so no release build can ship without one); the *private* key must be
moved offline after generation. Full key-handling and rotation rules: `docs/PUBLISHING.md §9.1`.

---

## 📥 Downloads & Multi-Platform Installers

PromptTest Studio is distributed as native desktop applications for Windows, macOS, and Linux:

- 🪟 **Windows (Winget — Recommended):**
  ```powershell
  winget install ShriramSingh.PromptTestStudio
  ```
- 🪟 **Windows (x64 Direct):** [Download `.exe` Installer](https://github.com/shriramsingh/prompttest-studio-site/releases/latest) (NSIS per-user install, bundled ADB)
- 🍎 **macOS (Apple Silicon & Intel):** [Download `.dmg`](https://github.com/shriramsingh/prompttest-studio-site/releases/latest) (Universal DMG package for macOS 12+)
- 🐧 **Linux (x64):** [Download `.AppImage`](https://github.com/shriramsingh/prompttest-studio-site/releases/latest) · [Download `.deb`](https://github.com/shriramsingh/prompttest-studio-site/releases/latest) (Ubuntu, Debian, and standalone distros)
- 🌐 **Interactive Download Portal:** [prompttest-studio-site/downloads.html](https://shriramsingh.github.io/prompttest-studio-site/downloads.html)
- 📋 **Release Changelog & Hashes:** [Changelog Page](https://shriramsingh.github.io/prompttest-studio-site/changelog.html)

---

## 🧭 Explore PromptTest Studio

- [Feature tour](https://shriramsingh.github.io/prompttest-studio-site/features.html): What the studio does, screen by screen.
- [Getting started](https://shriramsingh.github.io/prompttest-studio-site/getting-started.html): Install it, connect a device, and run a first test.
- [Downloads](https://shriramsingh.github.io/prompttest-studio-site/downloads.html): Latest Windows installer and every published release.
- [Release changelog](https://shriramsingh.github.io/prompttest-studio-site/changelog.html): What changed in each version.

---

## 📄 License

Proprietary & Confidential — All rights reserved. Copyright (c) 2026 Shriram Singh.
