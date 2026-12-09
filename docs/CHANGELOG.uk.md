# 📋 Історія змін

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-find--github--oss-blue)](../skills/find-github-oss/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

[🇬🇧 English](../CHANGELOG.md) | [🇷🇺 Русский](CHANGELOG.ru.md) | **[🇺🇦 Українська](CHANGELOG.uk.md)** | [🇰🇿 Қазақша](CHANGELOG.kk.md) | [🇩🇪 Deutsch](CHANGELOG.de.md) | [🇫🇷 Français](CHANGELOG.fr.md) | [🇪🇸 Español](CHANGELOG.es.md) | [🇯🇵 日本語](CHANGELOG.ja.md) | [🇵🇱 Polski](CHANGELOG.pl.md) | [🇹🇷 Türkçe](CHANGELOG.tr.md) | [🇨🇳 中文](CHANGELOG.zh.md) | [🇹🇼 繁體中文](CHANGELOG.zh-TW.md)

## 🚀 [0.4.0] - 2026-12-09

### ✨ Додано та покращено

- 📋 **Шаблон вердикту для одного репозиторію** — власна структура (License / Activity / Bus factor / CI / Risks / Production-safe?) для запитів «чи безпечний цей репозиторій?»; більше не потрібно імпровізувати таблицю на трьох кандидатах для одного репо.
- 🚀 **Явніші тригери** — в описі скіла з'явилися конкретні тригер-фрази («чи безпечний цей репозиторій для прод?», «порівняй 3 OSS варіанти для X», «найкраща self-hosted альтернатива SaaS-інструменту»), щоб скоротити недопопуск.
- 🧩 **Runner-ups (варті уваги)** — шаблон виводу дозволяє додати 1–2 додаткові рядки з позначкою «Also worth considering» (не жорсткий Defer), якщо користувачу потрібен ширший погляд, ніж 3 кандидати.
- 📖 **WHY замість жорстких caps** — 4–5 місць із жорсткими caps/MUST переформульовано як обґрунтування; HARD STOP залишається єдиним safety-шлюзом, який реально виграє від виділеного акценту.

## 🚀 [0.3.0] - 2026-12-09

### ✨ Додано та покращено

- 🎯 **Уніфіковано SKILL ↔ docs:** вердикт «6+ міс. неактивності = Defer (не відхилення)» уніфіковано у SKILL.md та всіх 12 README, з 90-денним вікном активності.
- 🔍 **Уточнено нишевий пошук:** `awesome-<domain>` роз’яснено як патерн назви репозиторія GitHub із конкретним прикладом пошуку.
- 🛡️ **Примітка про auto-approve:** HARD STOP тепер зазначено як рекомендаційний (advisory-only) у клієнтах з автозатвердженням; виконання належить шару дозволів на інструменти клієнта.

## 🚀 [0.2.0] - 2026-12-09

### ✨ Додано та покращено

- ⚡ Додано `TL;DR` і `Decision Framework`.
- 🛡️ Крок 5 посилено до `HARD STOP` (заборона verification-команд і `--dry-run`).
- 🧩 Додано Edge Cases і стандартизовану таблицю.

## [0.1.5] - 2026-12-09
- 🌍 Повний переклад README та CHANGELOG на 12 мов.
- 📚 Розширений каталог awesome-списків + динамічний пошук `awesome-<domain>` (v0.1.4).
- 🧩 Перевірка маніфесту проєкту, оцінка bus-factor та lock-in (v0.1.3).

## [0.1.4] - 2026-12-09
- 📚 Розширений каталог awesome-списків + динамічний пошук `awesome-<domain>`.

## [0.1.3] - 2026-12-09
- 🧩 Перевірка маніфесту проєкту, оцінка bus-factor та lock-in, приклад рядка в таблиці.

## [0.1.2] - 2026-12-09
- 🔗 Прямі URL каталогів, перевірки tests/CI та `postinstall`, таблиця порівняння.

## [0.1.1] - 2026-12-09
- 🎯 `When to Use This Skill`, кваліфікатори пошуку, `When Nothing Fits`.

## [0.1.0] - 2026-12-09
- 🎉 Перший випуск `find-github-oss`.
