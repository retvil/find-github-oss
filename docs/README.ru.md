# 🔎 find-github-oss

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-find--github--oss-blue)](../skills/find-github-oss/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**Скилл для ИИ-агента: поиск, проверка по коду и сравнение open-source решений на GitHub (библиотек, CLI, MCP-серверов и архитектурных референсов) без слепого доверия звёздам.**

[🇬🇧 English](../README.md) | **[🇷🇺 Русский](README.ru.md)** | [🇺🇦 Українська](README.uk.md) | [🇰🇿 Қазақша](README.kk.md) | [🇩🇪 Deutsch](README.de.md) | [🇫🇷 Français](README.fr.md) | [🇪🇸 Español](README.es.md) | [🇯🇵 日本語](README.ja.md) | [🇵🇱 Polski](README.pl.md) | [🇹🇷 Türkçe](README.tr.md) | [🇨🇳 中文](README.zh.md) | [🇹🇼 繁體中文](README.zh-TW.md)

## ✨ Что делает

- 🎯 **Чёткие триггеры и контекст проекта:** сначала проверяет текущие манифесты, чтобы избежать конфликтов и дублей.
- 🔍 **Кураторские awesome-листы и до-поиск:** прямые ссылки на `awesome`, `awesome-mcp-servers`, `public-apis`, `build-your-own-x`, `awesome-python`, `awesome-nodejs`, `awesome-go`, `awesome-cli-apps`, `awesome-selfhosted`, `awesome-security` + поиск `awesome-<domain>`.
- 🧪 **Проверка по коду:** читает манифесты, тесты/CI, bus factor, lock-in и скрытые ловушки (телеметрия, несовместимые с ОС extra, `postinstall`-скрипты).
- ⚖️ **Таблица сравнения и СТОП:** выдаёт единую таблицу (**выбор MVP**, **резерв**, **отложить**) и останавливается до любых установок.

## 🚀 Установка

Локально в проект (рекомендуется):

```bash
npx skills add retvil/find-github-oss --skill find-github-oss
```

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
