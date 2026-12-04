# Tinariox changelog

## v20.1.1 (beta) — 2026-12-04

Download: [release v20.1.1](../releases/tag/v20.1.1)

### Highlights

- **TTS bugfix: pauses** — longer pauses after paragraphs, headings, and list items; natural spacing between sentences
- **TTS bugfix: ranges** — «2-3 часа», «30-40 минут», «1-2 шт.» no longer spoken as «минус»
- **TTS bugfix: streaming** — spoken replies start while the answer is still generating (no wait for full text)
- **TTS bugfix: stress** — expanded Russian stress dictionary; corrected common mispronunciations
- **TTS: abbreviations & units** — «т.е.», «и т.д.», «шт.», temperature (°C/°F), dates/times expanded to words
- versionCode 31

SHA-256: `9a1545ab71692b6c52f75bb5c440ab089237332623a3b1b662d23f485e6710a6`

## v20.1.0 (beta) — 2026-12-03

Download: [release v20.1.0](../releases/tag/v20.1.0)

### Highlights

- **Nocturne redesign** — full visual pass: unified color/type/motion tokens, new bottom navigation and drawer, solid surfaces, serif/mono chrome
- **Chat** — persistent hero entity (tap → fullscreen), mood line under header, concept chips above input, cleaner message bubbles
- **Variation Lab** — presets, accents, surfaces, entity editor (form/colors/sliders), Interface section (stars, background, density)
- **Entity** — faux-3D rendering, touch feedback, smooth state loops
- **Knowledge graph** — constellation and neural visual modes, Nocturne chrome, stable scene under gestures
- **Tasks / Reminders** — separate surfaces in the drawer; plain-language capture; snooze; expandable cards for long titles
- versionCode 30

SHA-256: `c1d2741e55384b55fdf7c8800ddfb7e8a41e811b22e7b60947c4e5e0b34bf1ad`

## v20.0.9 (beta) — 2026-10-22

Download: [release v20.0.9](../releases/tag/v20.0.9)

### Highlights

- **Updater** — reliable in-app install via PackageInstaller (MIUI-safe), real error text, optional SHA-256 verify, truncated APK rejected
- versionCode 29

## v20.0.8 (beta) — 2026-10-22

Download: [release v20.0.8](../releases/tag/v20.0.8)

### Highlights

- Updater install path fixes; versionCode 28

## v20.0.7 (beta) — 2026-10-21

Download: [release v20.0.7](../releases/tag/v20.0.7)

### Highlights

- **STT calibration** — Settings → Voice: test-recognition button (live text/result) and VAD threshold slider; music/video duck while you speak
- **Word-number voice commands** — «громкость пятьдесят», timers with word numbers
- **TTS auto language** — replies spoken in the language of the text (ru/en and other Supertonic/system locales); stress marks only on Russian
- **Volume + media** — volume percent shown as 50/15 (33%), MODIFY_AUDIO_SETTINGS permission, media before OPEN_APP, clearer idle feedback
- **Skill duration parsing** — «полтора часа», «1.5 hours», «через полчаса», fractional-hour crash fix, null skill fallthrough to the LLM
- versionCode 27

SHA-256: 30962c0412c3390670caf8a7b5cba2cda621a1d7106141ae75f8b650e13a52f

## v20.0.6 (beta) — 2026-10-17

Download: [release v20.0.6](../releases/tag/v20.0.6)

### Highlights

- **Theme Studio** — custom three-color palette, accent picker, fonts, chat layout, wallpapers, named presets with JSON export/import
- **Russian voice** — Supertonic pronunciation frontend (dictionary stress + neural accentor), number/date/unit expansion, TTS Lab
- **Web & tools** - `web_search` back as a first-class tool, broader RU/EN triggers, per-tool toggles, system-prompt guide for local models
- **In-app updates** — daily GitHub release check, notification, in-app download + system install
- **Security hardening** — internal tokens stored encrypted, safer local-server traffic, stronger PIN hashing, integrity checks for the voice model and updates
- versionCode 26

SHA-256: `1FDB906AA3fdc463C021897E79AF2D50F016D4852DC981C24791A3C51932431E`


## v20.0.5-demo (beta) — 2026-10-13

Download: [release v20.0.5](../../releases/tag/v20.0.5)

### Highlights

- **Memory Garden** — new “Memory” menu section: full list of remembered facts (search, categories, inline edit, “Forget”), dialogue fragments, knowledge-graph portal, and “Erase all” with confirmation
- **RAG improvements** — document chunks actually injected into the answer context; new `query_documents` tool; better MiniLM embeddings (mean-pooling, bundled models) — more accurate document search, especially for Russian; web search no longer substitutes a random PDF on weak matches
- **Chat fixes** — no more stalled empty replies after tool calls; honest “nothing found” messages for documents; one automatic retry on transient HTTP 5xx
- **Diagnostics** — app logs mirrored to logcat in release builds (adb-friendly)
- versionCode 25

SHA-256: `C60419E959D0BDC7F2C692424FF2223133568F4424248A2190036EA28BE7C585`

## v20.0.2-demo (beta) — 2026-10-11

- Settings → Advanced: toggle “Hide chat from screenshots” (FLAG_SECURE), default ON
- versionCode 22

SHA-256: `7469B70236E99DEBFFED4FF255CB354FE23FF7784ABCF8093555F51C52023BA5`

## v20.0.1-demo (beta) — 2026-10-11

Bugfix release.

- FLAG_SECURE: chat hidden from screenshots and Recents preview
- PIN lockout counters persist across process death
- Release builds no longer fall back to the debug signing key
- versionCode 21

SHA-256: `A867EAAD8624D44E1F30747A9D3F43DDD975ACF8F0828BCEA2BA089A35E798A7`

## v20.0-demo (beta) — 2026-10-10

First public beta of the Tinariox Android app (APK-only distribution).

### Included

- Chat with local / OpenAI-compatible LLM servers (streaming)
- On-device voice input and speech output
- Companion onboarding and personalities
- Memory, facts, knowledge graph
- Tasks and reminders
- Document Q&A (PDF)
- LAN server discovery

### Not in this build

Some experimental features remain under development and are **not included** in the public beta. This release focuses on a stable core: chat, voice, companion, memory, tasks, documents.

### Files

- `app-release.apk` — ~198 MB, arm64, Android 8.0+
- SHA-256: `A485AAF32520F3598972D60A7870026DC212C6D63FB9D42CCFC4B42614D4363B`
