# Arance Releases

Official signed Android APK releases for **Arance** (`org.phireox.arance`) — a private, local-first, post-quantum encrypted, AI-native workspace.

> Source code is kept private. This repository hosts official release binaries, screenshots, and checksums only.

## Highlights

- **Package name**: `org.phireox.arance` (universal `arm64-v8a` + `x86_64` APK)
- **Quantum Vault**: Post-quantum encryption using NIST FIPS 203 **ML-KEM-768** + **PBKDF2-SHA256 (600,000 rounds)** + **XChaCha20-Poly1305**
- **Privacy & AI Data Guard**: Zero telemetry, `android:allowBackup="false"`, hard-blocked sensitive settings/keys/vault/encrypted notes, local-only on-demand AI memory, automatic secret redaction
- **Expanded AI Providers**: On-device (default), Google Gemini, Qwen (DashScope), OpenAI, Anthropic (Claude), DeepSeek, Groq, Mistral, OpenRouter, xAI (Grok), Cohere, Together AI, Ollama, llama.cpp, and Custom OpenAI-compatible
- **Local-First Workspace Features**: Home dashboard, Tasks & Reminders (priorities, recurrence, subtasks, offline notifications), Calendar month grid, Knowledge Graph & Backlinks, Templates gallery, Page History snapshots, Synced Blocks, Database Formulas/Rollups, and Gallery / Timeline / Chart views

## Screenshots

### Home & Editor

| Home (light) | Home (dark) |
| --- | --- |
| ![Home light](screenshots/home-desktop-light.png) | ![Home dark](screenshots/home-desktop-dark.png) |

| Editor (light) | Editor (dark) |
| --- | --- |
| ![Editor light](screenshots/editor-desktop-light.png) | ![Editor dark](screenshots/editor-desktop-dark.png) |

### Tasks, Calendar, Graph, Templates & Search

| Tasks & reminders | Calendar |
| --- | --- |
| ![Tasks & reminders](screenshots/tasks-desktop-light.png) | ![Calendar](screenshots/calendar-desktop-light.png) |

| Knowledge graph | Templates | Search & commands |
| --- | --- | --- |
| ![Knowledge graph](screenshots/graph-desktop-dark.png) | ![Templates](screenshots/templates-desktop-light.png) | ![Search & commands](screenshots/search-desktop-light.png) |

### Database Views

| Table | Board | Gallery |
| --- | --- | --- |
| ![Database table](screenshots/db-table-desktop-light.png) | ![Database board](screenshots/db-board-desktop-light.png) | ![Database gallery](screenshots/db-gallery-desktop-light.png) |

| Chart | Timeline |
| --- | --- |
| ![Database chart](screenshots/db-chart-desktop-light.png) | ![Database timeline](screenshots/db-timeline-desktop-light.png) |

### Privacy, AI & Settings

| Privacy & Quantum Vault | AI & On-device Memory | General |
| --- | --- | --- |
| ![Privacy & Quantum Vault](screenshots/settings-privacy-desktop-light.png) | ![AI & On-device Memory](screenshots/settings-ai-desktop-light.png) | ![General settings](screenshots/settings-general-desktop-light.png) |

### Mobile

| Home | Tasks | Calendar |
| --- | --- | --- |
| ![Home mobile](screenshots/home-phone-dark.png) | ![Tasks mobile](screenshots/tasks-phone-dark.png) | ![Calendar mobile](screenshots/calendar-phone-dark.png) |

| Board | Timeline | Privacy & Vault |
| --- | --- | --- |
| ![Board mobile](screenshots/db-board-phone-dark.png) | ![Timeline mobile](screenshots/db-timeline-phone-dark.png) | ![Privacy mobile](screenshots/settings-privacy-phone-dark.png) |

## Verify your download

Every release includes `Arance_<version>_android.apk.sha256`. Verify before installing:

```bash
sha256sum -c Arance_1.0.0_android.apk.sha256
```

**Signing certificate SHA-256**: `a8eb5be1b7a91e76e1cccba1a9bc26bd12e4a9f60d51e87d18b0ae5adfbc9d07`
