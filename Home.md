# CodeZer0 Desktop Wiki

**The coding agent from zero — now with a GUI.** CodeZer0 Desktop is the desktop companion to the [CodeZer0 CLI](https://github.com/chambtai-sys/CodeZer0): the same minimal, provider-agnostic coding agent, in an Electron app with a chat transcript, tool-call cards with diffs, and approval modals.

> ⚠️ **Open alpha.** This is `0.1.0-alpha.1`. Builds are **unsigned**, expect bugs and rough edges, and things will change. Please report problems and ideas via [GitHub issues](https://github.com/chambtai-sys/CodeZer0-Desktop/issues).

![Main window](https://raw.githubusercontent.com/chambtai-sys/CodeZer0-Desktop/main/docs/screenshots/01-main-window.png)

## Pages

- [[Getting Started]] — download the alpha, first run, offline demo
- [[FAQ]] — unsigned builds, providers, safety model

## Features

- **Any model, anywhere** — OpenAI, OpenRouter, Ollama, LM Studio, or any OpenAI-compatible `/chat/completions` endpoint with tool calls. Presets built into Settings.
- **Four core tools + two** — `read`, `write`, `edit`, `bash`, plus `grep` and `list_files`, confined to the workspace folder you pick.
- **Plan / Build modes** — plan is strictly read-only; build can act.
- **Approvals with diffs** — every write, edit, and shell command shows a diff (or the command) in a modal before it runs.
- **Sandbox levels** — `read-only`, `workspace-write` (default), `full-access`.
- **Sessions** — append-only JSONL history in the sidebar.
- **Project context** — `AGENTS.md` / `CODEZER0.md` in your workspace loads automatically; `@path/to/file` inlines a file into your prompt.
- **Offline demo** — one click runs a scripted fake model through the real agent loop and real tools. No API key, no network.
- **Zero runtime dependencies** — plain JavaScript; Electron is the only dependency, and the agent core (`src/core/`) has no Electron imports at all.

## Links

- [Repository](https://github.com/chambtai-sys/CodeZer0-Desktop)
- [Alpha pre-release](https://github.com/chambtai-sys/CodeZer0-Desktop/releases/tag/v0.1.0-alpha.1) — Windows, macOS, Linux installers
- [Real screenshots](https://github.com/chambtai-sys/CodeZer0-Desktop/tree/main/docs/screenshots)
- License: MIT