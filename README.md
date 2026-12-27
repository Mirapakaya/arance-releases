# Arance Releases

Official signed Android APK releases for **Arance** (`org.phireox.arance`) — a private, local-first, post-quantum encrypted, AI-native workspace.

> Source code is kept private. This repository hosts official release binaries and checksums only.

## Highlights

- **Package name**: `org.phireox.arance` (universal `arm64-v8a` + `x86_64` APK)
- **Quantum Vault**: Post-quantum encryption using NIST FIPS 203 **ML-KEM-768** + **PBKDF2-SHA256 (600,000 rounds)** + **XChaCha20-Poly1305**
- **Privacy & AI Data Guard**: Zero telemetry, `android:allowBackup="false"`, hard-blocked sensitive settings/keys/vault/encrypted notes, local-only on-demand AI memory, automatic secret redaction
- **Expanded AI Providers**: On-device (default), Google Gemini, Qwen (DashScope), OpenAI, Anthropic (Claude), DeepSeek, Groq, Mistral, OpenRouter, xAI (Grok), Cohere, Together AI, Ollama, llama.cpp, and Custom OpenAI-compatible
- **Local-First Workspace Features**: Home dashboard, Tasks & Reminders (priorities, recurrence, subtasks, offline notifications), Calendar month grid, Knowledge Graph & Backlinks, Templates gallery, Page History snapshots, Synced Blocks, Database Formulas/Rollups, and Gallery / Timeline / Chart views

## Verify your download

Every release includes `Arance_<version>_android.apk.sha256`. Verify before installing:

```bash
sha256sum -c Arance_1.0.0_android.apk.sha256
```

**Signing certificate SHA-256**: `a8eb5be1b7a91e76e1cccba1a9bc26bd12e4a9f60d51e87d18b0ae5adfbc9d07`
