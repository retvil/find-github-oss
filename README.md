# 🔍 find-github-oss

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE) [![Agent Skill](https://img.shields.io/badge/agent--skill-SKILL.md-blue)](skills/find-github-oss/SKILL.md) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/retvil/find-github-oss/pulls)

**Stop AI coding agents from picking abandoned repos or hype wrappers — a structured GitHub open-source discovery and code-level vetting skill.**

**[🇬🇧 English](README.md)** | [🇷🇺 Русский](docs/README.ru.md) | [🇺🇦 Українська](docs/README.uk.md) | [🇰🇿 Қазақша](docs/README.kk.md) | [🇩🇪 Deutsch](docs/README.de.md) | [🇫🇷 Français](docs/README.fr.md) | [🇪🇸 Español](docs/README.es.md) | [🇯🇵 日本語](docs/README.ja.md) | [🇵🇱 Polski](docs/README.pl.md) | [🇹🇷 Türkçe](docs/README.tr.md) | [🇨🇳 中文](docs/README.zh.md) | [🇹🇼 繁體中文](docs/README.zh-TW.md)

## ✨ Why use this?

- 🧹 **Filters out noise:** rejects archived repos, empty AI wrappers, and unmaintained projects regardless of star count.
- 🔬 **Inspects real code:** checks `pyproject.toml`, `package.json`, `Dockerfile`, and recent meaningful commits instead of trusting `README.md` marketing.
- ⚖️ **Clear comparison:** delivers up to 3 verified options with an explicit **MVP pick**, **fallback**, and **what to defer**.
- 🛡️ **Safe by default:** never runs `pip install`, `npm i`, or `npx skills add` without your explicit confirmation.

## 📦 Local Installation (Recommended)

Run from your project root (without `-g`, so it stays scoped to your project):

```bash
npx skills add retvil/find-github-oss --skill find-github-oss
```

## ⚙️ How It Works

1. 🎯 **Define constraints** — language/stack, target OS, acceptable licenses (`MIT`/`Apache-2.0`/`BSD` vs `GPL`), local vs cloud, and hardware limits.
2. 🔎 **Targeted search** — checks curated catalogs (`awesome-mcp-servers`, `public-apis`, `build-your-own-x`, `awesome-claude-plugins`) and focused GitHub queries.
3. 🧪 **Strict filtering** — verifies active maintenance, open critical issues, and actual codebase structure.
4. 📊 **Structured output** — compares up to 3 candidates (link, license, stack, pros/cons, integration effort, data privacy).
5. 🛑 **STOP** — waits for your approval before installing anything.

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
