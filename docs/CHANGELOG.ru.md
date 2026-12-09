# 📋 История изменений

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-find--github--oss-blue)](../skills/find-github-oss/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

[🇬🇧 English](../CHANGELOG.md) | **[🇷🇺 Русский](CHANGELOG.ru.md)** | [🇺🇦 Українська](CHANGELOG.uk.md) | [🇰🇿 Қазақша](CHANGELOG.kk.md) | [🇩🇪 Deutsch](CHANGELOG.de.md) | [🇫🇷 Français](CHANGELOG.fr.md) | [🇪🇸 Español](CHANGELOG.es.md) | [🇯🇵 日本語](CHANGELOG.ja.md) | [🇵🇱 Polski](CHANGELOG.pl.md) | [🇹🇷 Türkçe](CHANGELOG.tr.md) | [🇨🇳 中文](CHANGELOG.zh.md) | [🇹🇼 繁體中文](CHANGELOG.zh-TW.md)

## 🚀 [0.4.0] - 2026-12-09

### ✨ Добавлено и улучшено

- 📋 **Шаблон вердикта для одного репозитория** — собственная структура (License / Activity / Bus factor / CI / Risks / Production-safe?) для запросов «безопасен ли этот репо?»; больше не нужно импровизировать таблицу на трёх кандидатов для одного репо.
- 🚀 **Более явные триггеры** — в описании скилла появились конкретные фразы-триггеры («безопасен ли этот репо для прода?», «сравни 3 OSS варианта для X», «лучшая self-hosted альтернатива SaaS-инструменту»), чтобы сократить недопопуск.
- 🧩 **Runner-ups (достоинство упоминания)** — шаблон вывода позволяет добавить 1–2 дополнительных строки с пометкой «Also worth considering» (не жёсткий Defer), если пользователю нужен более широкий взгляд, чем 3 кандидата.
- 📖 **WHY вместо жёстких caps** — 4–5 мест с жёсткими caps/MUST переформулированы как обоснование; HARD STOP остаётся единственным safety-шлюзом, который от выделенного акцента реально выигрывает.

## 🚀 [0.3.0] - 2026-12-09

### ✨ Добавлено и улучшено

- 🎯 **Согласованность SKILL ↔ docs:** вердикт «6+ мес. без активности = Defer (не отклонение)» унифицирован в SKILL.md и всех 12 README, с 90-дневным окном активности.
- 🔍 **Нишевый поиск уточнён:** `awesome-<domain>` разъяснено как паттерн имени репо на GitHub с конкретным примером поиска.
- 🛡️ **Примечание о auto-approve:** HARD STOP теперь указано как рекомендуемое (advisory-only) в клиентах с авто-одобрением; принудительное исполнение — зона слоя разрешений инструментов клиента.

## 🚀 [0.2.0] - 2026-12-09

### ✨ Добавлено и улучшено

- ⚡ Добавлены `TL;DR` и `Decision Framework` (канал поиска vs квалификаторы GitHub).
- 🛡️ Шаг 5 усилен до `HARD STOP` с протоколом явного подтверждения (запрещены verification-команды и `--dry-run`).
- 🧩 Добавлены Edge Cases (уже названный репозиторий, приватность, тяжёлые зависимости) и единый шаблон таблицы.

## [0.1.5] - 2026-12-09
- 🌍 Полный перевод README и CHANGELOG на 12 языков.
- 📚 Расширенный каталог awesome-списков + динамический поиск `awesome-<domain>` (v0.1.4).
- 🧩 Проверка манифеста проекта, оценка bus-factor и lock-in (v0.1.3).

## [0.1.4] - 2026-12-09
- 📚 Расширенный каталог awesome-списков + динамический поиск `awesome-<domain>`.

## [0.1.3] - 2026-12-09
- 🧩 Проверка манифеста проекта, оценка bus-factor и lock-in, строка примера в таблице.

## [0.1.2] - 2026-12-09
- 🔗 Прямые URL каталогов, проверки tests/CI и `postinstall`, таблица сравнения.

## [0.1.1] - 2026-12-09
- 🎯 `When to Use This Skill`, квалификаторы поиска, `When Nothing Fits`.

## [0.1.0] - 2026-12-09
- 🎉 Первый выпуск `find-github-oss`.
