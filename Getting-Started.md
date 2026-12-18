# Getting Started

## Download the alpha

Grab the [v0.1.0-alpha.1 pre-release](https://github.com/chambtai-sys/CodeZer0-Desktop/releases/tag/v0.1.0-alpha.1):

| OS | File |
| --- | --- |
| Windows | `CodeZer0-Desktop-0.1.0-alpha.1-setup.exe` (installer) or `-portable.exe` |
| macOS | `CodeZer0-Desktop-0.1.0-alpha.1-x64.dmg` / `-arm64.dmg` |
| Linux | `CodeZer0-Desktop-0.1.0-alpha.1.AppImage` |

Builds are **unsigned** in the alpha, so your OS will warn you:

- **Windows:** SmartScreen → "More info" → "Run anyway".
- **macOS:** right-click the app → "Open" (or allow it in System Settings → Privacy & Security).
- **Linux:** `chmod +x CodeZer0-Desktop-*.AppImage` then run it.

## First run

1. Pick a workspace folder — tools are confined to it.
2. Click the **offline demo** to see the real agent loop run with tool cards and diffs. No API key, no network.
3. Open **Settings**, pick a provider preset (OpenAI, OpenRouter, Ollama, LM Studio, or any OpenAI-compatible endpoint), add your key if needed, and pick a model.
4. Choose **Plan** (read-only) or **Build** (can act, with approvals), and a sandbox level.
5. Ask it to do something. Every write, edit, and shell command shows a diff or the exact command in an approval modal before it runs.

![Offline demo with tool cards](https://raw.githubusercontent.com/chambtai-sys/CodeZer0-Desktop/main/docs/screenshots/02-offline-demo.png)

## Run from source

```bash
git clone https://github.com/chambtai-sys/CodeZer0-Desktop.git
cd CodeZer0-Desktop
npm install
npm start
```

Tests need no Electron install — the core is pure Node:

```bash
npm test
```