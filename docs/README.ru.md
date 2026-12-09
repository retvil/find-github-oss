# 🔍 find-github-oss

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Agent Skill](https://img.shields.io/badge/agent--skill-SKILL.md-blue)](../skills/find-github-oss/SKILL.md)

**Навык для ИИ-агентов (Claude Code, OpenCode Desktop, MiMo Code): поиск, фильтрация от мусора и сравнение open-source решений на GitHub по реальному коду.**

[🇬🇧 English](../README.md) | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.uk.md) | [🇰🇿 Қазақша](README.kk.md) | [🇩🇪 Deutsch](README.de.md) | [🇫🇷 Français](README.fr.md) | [🇪🇸 Español](README.es.md) | [🇯🇵 日本語](README.ja.md) | [🇵🇱 Polski](README.pl.md) | [🇹🇷 Türkçe](README.tr.md) | [🇨🇳 中文](README.zh.md) | [🇹🇼 繁體中文](README.zh-TW.md)

## ✨ Зачем это нужно

- 🧹 **Отсеивает мусор:** отклоняет архивные репо, пустые обёртки и заброшенные проекты вне зависимости от звёзд.
- 🔬 **Смотрит в код:** проверяет `pyproject.toml`, `package.json`, `Dockerfile` и свежие коммиты вместо маркетинга в README.
- ⚖️ **Чёткое сравнение:** выдаёт до 3 проверенных вариантов: **выбор для MVP**, **резерв** и **что отложить**.
- 🛡️ **Безопасно по умолчанию:** ничего не устанавливает без вашего явного «ДА».

## 📦 Локальная установка (без `-g`)

```bash
npx skills add retvil/find-github-oss --skill find-github-oss
```

## ⚙️ Как это работает

1. 🎯 **Constraints** (`stack`, `OS`, `MIT/Apache-2.0` vs `GPL`, local vs cloud)
2. 🔎 **Targeted search** (`awesome-mcp-servers`, `public-apis`, `build-your-own-x`, GitHub)
3. 🧪 **Strict filtering** (`pyproject.toml`, `package.json`, `Dockerfile`, commits)
4. 📊 **Compare up to 3 candidates** (MVP pick, fallback, defer)
5. 🛑 **STOP** — wait for explicit user approval

## 💖 Автор и поддержка

**Alex "Nod33Eset" Myasoedov** · [GitHub](https://github.com/retvil) · [sdinc.dev](https://sdinc.dev)

**Crypto:**

- ₿ BTC: `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON: `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20): `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20): `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL): `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 Лицензия

MIT
