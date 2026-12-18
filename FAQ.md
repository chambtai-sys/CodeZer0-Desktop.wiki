# FAQ

## Why does my OS warn me about the installer?

Alpha builds are unsigned — no code-signing certificate yet. Windows SmartScreen: "More info" → "Run anyway". macOS: right-click → "Open", or allow it in System Settings → Privacy & Security. Signed builds and macOS notarization are on the roadmap.

## Which providers work?

OpenAI, OpenRouter, Ollama, LM Studio, or any OpenAI-compatible `/chat/completions` endpoint with tool calls. Presets are built into Settings. Local models need tool-calling support for the agent loop to work.

## Do I need an API key to try it?

No — the offline demo runs a scripted fake model through the real agent loop and real tools, one click, no key and no network.

## How does the safety model work?

- The renderer has **no Node access** (`contextIsolation` on, `nodeIntegration` off, sandboxed); it talks to the main process through a narrow preload bridge.
- Tools are **confined to the workspace** you choose — path escapes are rejected — unless you explicitly pick the `full-access` sandbox.
- **Write/edit/bash ask first**, with a diff or the exact command. Plan mode and the `read-only` sandbox cannot mutate anything at all.
- Your **API key is stored locally only**, in the app's user-data `settings.json`. In this alpha it is plain text on disk — treat that file like a credential. OS keychain storage is on the roadmap.
- The sandbox is **policy-level, not an OS jail**: an approved `bash` command runs with your user's permissions. Read commands before approving them.

![Approval modal](https://raw.githubusercontent.com/chambtai-sys/CodeZer0-Desktop/main/docs/screenshots/03-approval-modal.png)

## How is this related to CodeZer0 CLI?

Same agent design — minimal core, four tools, JSONL sessions, Plan/Build, approvals, sandbox — with a GUI instead of a terminal. The lessons come from Pi, OpenCode, and Codex; no code was copied from any of them.

## What's on the roadmap?

Streaming replies, OS keychain storage for the API key, signed builds, session resume/branching, a file tree panel, `@file` autocomplete, auto-update, and a shared core with the CLI.