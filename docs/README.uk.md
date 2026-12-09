# 🔎 find-github-oss

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-find--github--oss-blue)](../skills/find-github-oss/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**Скіл для ШІ-агента: пошук, перевірка за кодом та порівняння open-source репозиторіїв GitHub (бібліотек, CLI-інструментів, MCP-серверів і архітектурних референсів) без сліпої довіри до зірок.**

[🇬🇧 English](../README.md) | [🇷🇺 Русский](README.ru.md) | **[🇺🇦 Українська](README.uk.md)** | [🇰🇿 Қазақша](README.kk.md) | [🇩🇪 Deutsch](README.de.md) | [🇫🇷 Français](README.fr.md) | [🇪🇸 Español](README.es.md) | [🇯🇵 日本語](README.ja.md) | [🇵🇱 Polski](README.pl.md) | [🇹🇷 Türkçe](README.tr.md) | [🇨🇳 中文](README.zh.md) | [🇹🇼 繁體中文](README.zh-TW.md)

## ✨ Що робить

- ⚡ **TL;DR та Decision Framework:** швидкий 5-кроковий workflow і чітка матриця, що співвідносить завдання користувача з каналами пошуку та кваліфікаторами GitHub.
- 🎯 **Контекст проєкту та Edge Cases:** спочатку перевіряє маніфести; обробляє іменні репозиторії (vetting-only), проєкти, чутливі до приватності, і важкі залежності.
- 🔍 **Кураторські awesome-списки та динамічний пошук:** прямі посилання на 10 ключових каталогів + пошук `awesome-<domain>`.
- 🧪 **Перевірка за кодом:** інспектує маніфести, тести/CI, bus factor, lock-in і приховані пастки (телеметрія, скрипти `postinstall`).
- 🛑 **Стандартизований вивід та HARD STOP:** видає детерміновану таблицю порівняння (**MVP pick**, **Fallback**, **Defer** + опціональні runner-ups «Also worth considering») і блокує встановлення, прогони перевірки та `--dry-run` зонди без явного затвердження.
- 📋 **Вердикт для одного репозиторію:** власний шаблон (License / Activity / Bus factor / CI / Risks / Production-safe?) для запитів «чи безпечний цей репо?».
- 🚀 **Явніші тригери:** в описі скіла є конкретні тригер-фрази, щоб скоротити недопопуск.

## 📖 Як користуватись

Встановіть скіл, а потім попросіть агента знайти або порівняти open-source рішення:

```
"Знайди найкращий OSS для розподілених черг завдань на Python"
"Чи безпечний цей GitHub-репозиторій для продакшену? <URL>"
"Порівняй Celery vs RQ vs Dramatiq — MVP pick / Fallback / Defer"
"Яка self-hosted альтернатива нашому SaaS-дашборду?"
```

Агент:
1. Перевіряє маніфести вашого проєкту, щоб уникнути конфліктів.
2. Шукає по кураторських awesome-списах + GitHub.
3. Перевіряє: bus factor, CI, телеметрію, пастки `postinstall`.
4. Виводить стандартизовану таблицю порівняння.
5. **STOP** — без вашого явного затвердження встановлення не відбувається.

## 🔍 Стратегія пошуку

Скіл використовує двоспільний підхід:

**Tier 1: Кураторські каталоги (10 awesome-списків)**
- [Awesome meta-index](https://github.com/sindresorhus/awesome) — знаходьте списки по доменах
- [MCP-сервери](https://github.com/punkpeye/awesome-mcp-servers)
- [Публічні API](https://github.com/public-apis/public-apis)
- [Build-your-own-x](https://github.com/codecrafters-io/build-your-own-x)
- [Python](https://github.com/vinta/awesome-python)
- [Node.js / TS](https://github.com/sindresorhus/awesome-nodejs)
- [Go](https://github.com/avelino/awesome-go)
- [CLI-інструменти](https://github.com/agarrharr/awesome-cli-apps)
- [Self-hosted / Docker](https://github.com/awesome-selfhosted/awesome-selfhosted)
- [Безпека](https://github.com/sbilly/awesome-security)

**Tier 2: Цільовий пошук на GitHub**
- Бібліотеки: `<task> language:<lang> stars:>100`
- MCP-сервери: `<tool> topic:mcp-server`
- Архітектурні референси: `<domain> stars:>200`
- Нишеві домени: `awesome-<domain>` — патерн **назви репозиторія на GitHub** (не CLI-команда), наприклад `awesome-mcp-server` → https://github.com/search?q=awesome-mcp-server&type=repositories. Або `topic:awesome <domain>`

## 🛡️ Критерії перевірки

Агент **відхиляє** кандидатів:
- ❌ Архівні / непідтримувані репозиторії
- ❌ Без CI, без тестів або падаючий CI
- ❌ Bus factor = 1 (один неактивний автор)
- ❌ Обов'язкова хмарна телеметрія або авторизація
- ❌ Підозрілі скрипти `postinstall` / збірки
- ❌ Конфлікти ліцензій (наприклад, GPL в MIT-проєкті)
- ❌ Важкі залежності, що не вміщуються у ваші апаратні можливості

Агент **інспектує**:
- ✅ `LICENSE`, `README.md`, `package.json` / `pyproject.toml` / `Cargo.toml`
- ✅ `.github/workflows` (стан CI, покритість тестами)
- ✅ `CODEOWNERS` (bus factor)
- ✅ Коміти за останні 30 днів (активність)
- ✅ Відкриті issues (критичні баги, запити на функції)

**Вікно активності (90 днів):** <30 дн. = активний · 30–90 дн. = підозрілий (перевірте перед вибором) · 6+ міс. = **Defer** (не відхилення)

## 📊 Формат виводу

Агент видає стандартизовану таблицю порівняння:

| # | Кандидат | Ліцензія | Стек | Активність / CI | Ризики / Приватність | Вердикт |
|---|---|---|---|---|---|---|
| 1 | [owner/repo](https://github.com/owner/repo) | MIT | Python 3.11+ | Останній коміт: 2 дн. тому, CI зелений | Локально, без телеметрії | **MVP pick** |
| 2 | [owner/repo](https://github.com/owner/repo) | Apache-2.0 | Node 18+ | Останній коміт: 1 тиж. тому, 3 відкриті критичні issue | Хмарна телеметрія | Fallback |
| 3 | [owner/repo](https://github.com/owner/repo) | GPL | Go 1.21 | Останній коміт: 6 міс. тому, неактивний | Конфлікт ліцензій | **Defer** |
| — | [owner/repo](https://github.com/owner/repo) | [ліцензія] | [стек] | [активність] | [ризики] | Also worth considering |

**Рекомендація:** «Встанови #1, якщо [умова], інакше #2, якщо [умова]»

Для запитів «чи безпечний цей один репозиторій?» агент використовує шаблон **вердикту для одного репозиторію**:

| Сигнал | Висновок |
|---|---|
| License | [SPDX + примітка в 1 рядок] |
| Activity | [останній коміт, частота виходів] |
| Bus factor | [n контриб'юторів за останні 90 дн.] |
| CI / тести | [workflows, покритість] |
| Ключові ризики | [телеметрія, postinstall, lock-in] |
| Production-safe? | **Так / Ні / Defer** + причина в 1 рядок |

**HARD STOP:** без явного затвердження користувача не виконуються ні встановлення, ні прогон перевірки, ні `--dry-run` зонди.

> **Примітка:** якщо ваш агентський клієнт працює в режимі автозатвердження (auto-approve), HARD STOP має лише рекомендаційний характер — виконання належить шару дозволів на інструменти клієнта (ask/deny).

## ❓ FAQ

**П: Що робити, якщо жоден OSS не відповідає вимогам?**
В: Агент пояснить, чому кандидатів відхилено, і запропонує або мінімальну власну реалізацію, або перевірений non-OSS/API альтернативний варіант.

**П: Чи можна пропустити порівняння і одразу встановити найкращого кандидата?**
В: Ні. Агент дотримується HARD STOP — кожну команду потрібно явно затвердити до запуску.

**П: Чи працює скіл офлайн?**
В: Ні. Потрібен доступ у мережу до GitHub і кураторських каталогів.

**П: Чи можна налаштувати каталог awesome-списків?**
В: Так. Відредагуйте `skills/find-github-oss/SKILL.md`, щоб додати/видалити URL каталогів чи кваліфікатори пошуку.

## 🚀 Встановлення

Локально у проєкт (рекомендовано):

```bash
npx skills add retvil/find-github-oss --skill find-github-oss
```

## 🤝 Внесок

- Баги / фічі — через [GitHub Issues](https://github.com/retvil/find-github-oss/issues)
- Переклади — у `docs/README.<lang>.md` і `docs/CHANGELOG.<lang>.md`
- Пропозиції щодо нових каталогів awesome-списків та критеріїв перевірки

## 💖 Автор і підтримка

**Alex "Nod33Eset" Myasoedov** · [GitHub](https://github.com/retvil) · [sdinc.dev](https://sdinc.dev)

**Crypto:**

- ₿ BTC: `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON: `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20): `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20): `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL): `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 Ліцензія

MIT
