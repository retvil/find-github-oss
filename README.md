# 🔎 find-github-oss

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE) [![Skill](https://img.shields.io/badge/skill-find--github--oss-blue)](skills/find-github-oss/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](README.md)

**Agent skill for searching, vetting, and comparing open-source GitHub repositories (libraries, CLI tools, MCP servers, and architecture references) without blindly trusting star counts.**

**[🇬🇧 English](README.md)** | [🇷🇺 Русский](docs/README.ru.md) | [🇺🇦 Українська](docs/README.uk.md) | [🇰🇿 Қазақша](docs/README.kk.md) | [🇩🇪 Deutsch](docs/README.de.md) | [🇫🇷 Français](docs/README.fr.md) | [🇪🇸 Español](docs/README.es.md) | [🇯🇵 日本語](docs/README.ja.md) | [🇵🇱 Polski](docs/README.pl.md) | [🇹🇷 Türkçe](docs/README.tr.md) | [🇨🇳 中文](docs/README.zh.md) | [🇹🇼 繁體中文](docs/README.zh-TW.md)

## ✨ What it does

- 🎯 **Clear triggers & project context:** checks existing project manifests first to avoid conflicts and duplicates.
- 🔍 **Curated awesome-lists & dynamic search:** direct links to `awesome`, `awesome-mcp-servers`, `public-apis`, `build-your-own-x`, `awesome-python`, `awesome-nodejs`, `awesome-go`, `awesome-cli-apps`, `awesome-selfhosted`, `awesome-security` + `awesome-<domain>` search.
- 🧪 **Code-level vetting:** inspects manifests, tests/CI, bus factor, lock-in, and hidden traps (telemetry, OS-incompatible extras, `postinstall` scripts).
- ⚖️ **Comparison table & STOP:** outputs a structured table (**MVP pick**, **Fallback**, **Defer**) and stops before installing anything.

## 🚀 Install

Local to your project (recommended):

```bash
npx skills add retvil/find-github-oss --skill find-github-oss
```

## 💖 Author & support

**Alex "Nod33Eset" Myasoedov** · [GitHub](https://github.com/retvil) · [sdinc.dev](https://sdinc.dev)

**Crypto:**

- ₿ BTC: `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON: `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20): `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20): `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL): `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 License

MIT
