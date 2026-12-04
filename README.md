# Tinariox

**Local-first AI companion for Android.** Talks with voice, remembers you, helps with tasks — powered by the LLM **you** choose: local (Ollama, LM Studio) or any OpenAI-compatible cloud endpoint. No Tinariox account.

> **Early beta.** Expect bugs. Some experimental features are still in development and are not in this build.

[Русская версия](README.ru.md)

**🆕 Latest: [v20.1.1 · TTS bugfix](../../releases/tag/v20.1.1)** — natural pauses between paragraphs/headings/lists, correct number ranges, streaming speech starts mid-reply, expanded stress dictionary. See [CHANGELOG](CHANGELOG.md).

<p align="center">
  <img src="docs/screenshots/entity-fullscreen.jpg" width="220" alt="Entity fullscreen">
  <img src="docs/screenshots/lab-companion.jpg" width="220" alt="Variation Lab">
  <img src="docs/screenshots/nav-drawer.jpg" width="220" alt="Navigation drawer">
</p>

<p align="center">
  <img src="docs/screenshots/lab-entity.jpg" width="220" alt="Entity editor">
  <img src="docs/screenshots/knowledge-graph.jpg" width="220" alt="Knowledge graph">
  <img src="docs/screenshots/tasks.jpg" width="220" alt="Tasks">
</p>

## What works in this beta

| Area | What you get |
|------|----------------|
| **Chat** | Streaming chat with LM Studio, Ollama, KoboldCpp, text-generation-webui, or any OpenAI-compatible server (Wi-Fi / LAN or cloud URL) |
| **Voice** | On-device speech input and spoken replies (STT/TTS) |
| **Companion** | Personalities, mood, first-meeting onboarding — not a faceless bot |
| **Memory** | Memory Garden: facts about you (search, edit, forget), dialogue fragments, knowledge graph |
| **Tasks** | Reminders and tasks in plain language, with calendar-style views |
| **Documents** | Load PDFs and ask questions about your own files |
| **Your endpoint** | Local server or cloud OpenAI-compatible API — your choice; with a local model, chats stay on your LAN |

## Nocturne (v20.1.0)

- Dark instrument-panel UI with unified color, type, and motion tokens
- New bottom navigation and grouped drawer
- Persistent hero entity in chat (tap → fullscreen), mood line, concept chips
- Variation Lab: presets, accents, surfaces, entity editor, Interface section
- Knowledge graph: constellation / neural visual modes

## Install

1. Download the latest APK from [Releases](../../releases).
2. On your phone, allow installation from this source when Android asks.
3. Open the app and connect your LLM server (see below).

**Requirements:** Android 8.0+ (API 26), **arm64**.

**APK:** `Tinariox-20.1.1.apk` (~216 MB — includes bundled on-device speech models).

**SHA-256 (v20.1.1):**

```
9a1545ab71692b6c52f75bb5c440ab089237332623a3b1b662d23f485e6710a6
```

Verify after download (example):

```powershell
Get-FileHash .\Tinariox-20.1.1.apk -Algorithm SHA256
```

## Connect your LLM server

| Method | How |
|--------|-----|
| **Wi-Fi / LAN** | Run LM Studio or Ollama on your computer in the same network. In Tinariox settings enter the computer’s IP (e.g. `192.168.1.10`). LAN auto-discovery is supported. |
| **Cloud** | Server type `OpenAI-compatible` + your provider URL. |

Firewall tips: allow the app’s port on your PC (LM Studio often `1234`, Ollama `11434`).

## Feedback

Found a bug or have an idea? Open an [issue](../../issues) — device model, Android version, and your LLM server help a lot.

## Support the project

Tinariox is free. If it is useful, you can support further development — new voices, stability, and the modules still in progress:

- **Boosty:** [boosty.to/severnyiveter/donate](https://boosty.to/severnyiveter/donate)
- **USDT (Solana):** `AexDs2eE1HBPLoBM3HGMkkfdSNjZQuVn8F72rTYtSGLv`

Donations are optional and do not unlock paid features — everything in the app stays free.

## License

Tinariox is free proprietary software; source code is closed. See [LICENSE](LICENSE).

Third-party components and their licenses: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

<sub>Tinariox — local AI companion. Your data stays with you.</sub>