# 🔎 find-github-oss

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-find--github--oss-blue)](../skills/find-github-oss/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**Скилл для ИИ-агента: поиск, проверка по коду и сравнение open-source репозиториев GitHub (библиотек, CLI-утилит, MCP-серверов и архитектурных референсов) без слепого доверия звёздам.**

[🇬🇧 English](../README.md) | **[🇷🇺 Русский](README.ru.md)** | [🇺🇦 Українська](README.uk.md) | [🇰🇿 Қазақша](README.kk.md) | [🇩🇪 Deutsch](README.de.md) | [🇫🇷 Français](README.fr.md) | [🇪🇸 Español](README.es.md) | [🇯🇵 日本語](README.ja.md) | [🇵🇱 Polski](README.pl.md) | [🇹🇷 Türkçe](README.tr.md) | [🇨🇳 中文](README.zh.md) | [🇹🇼 繁體中文](README.zh-TW.md)

## ✨ Что делает

- ⚡ **TL;DR и Decision Framework:** быстрый 5-шаговый workflow и ясная матрица, сопоставляющая задачи пользователя с каналами поиска и квалификаторами GitHub.
- 🎯 **Контекст проекта и Edge Cases:** сначала проверяет манифесты; обрабатывает именованные репозитории (vetting-only), чувствительные к приватности проекты и тяжёлые зависимости.
- 🔍 **Кураторские awesome-листы и динамический поиск:** прямые ссылки на 10 ключевых каталогов + поиск `awesome-<domain>`.
- 🧪 **Проверка по коду:** инспектирует манифесты, тесты/CI, bus factor, lock-in и скрытые ловушки (телеметрия, скрипты `postinstall`).
- 🛑 **Стандартизированный вывод и HARD STOP:** выдаёт детерминированную таблицу сравнения (**MVP pick**, **Fallback**, **Defer** + опциональные runner-ups «Also worth considering») и блокирует установки, прогон проверки и `--dry-run`-зонды без явного одобрения.
- 📋 **Вердикт для одного репозитория:** собственный шаблон (License / Activity / Bus factor / CI / Risks / Production-safe?) для запросов «безопасен ли этот репо?».
- 🚀 **Более явные триггеры:** в описании скилла есть конкретные фразы-триггеры, чтобы сократить недопопуск.

## 📖 Как пользоваться

Установите скилл, а затем попросите агента найти или сравнить open-source решения:

```
"Найди лучший OSS для распределённых очередей задач на Python"
"Этот GitHub-репозиторий безопасен для продакшена? <URL>"
"Сравни Celery vs RQ vs Dramatiq — MVP pick / Fallback / Defer"
"Какая self-hosted альтернатива нашему SaaS-дашборду?"
```

Агент:
1. Проверяет манифесты вашего проекта, чтобы избежать конфликтов.
2. Ищет по кураторским awesome-листам + GitHub.
3. Проверяет: bus factor, CI, телеметрия, ловушки `postinstall`.
4. Выводит стандартизированную таблицу сравнения.
5. **STOP** — без вашего явного одобрения установка не производится.

## 🔍 Стратегия поиска

Скилл использует двухуровневый подход:

**Tier 1: Кураторские каталоги (10 awesome-листов)**
- [Awesome meta-index](https://github.com/sindresorhus/awesome) — находите списки по доменам
- [MCP-серверы](https://github.com/punkpeye/awesome-mcp-servers)
- [Публичные API](https://github.com/public-apis/public-apis)
- [Build-your-own-x](https://github.com/codecrafters-io/build-your-own-x)
- [Python](https://github.com/vinta/awesome-python)
- [Node.js / TS](https://github.com/sindresorhus/awesome-nodejs)
- [Go](https://github.com/avelino/awesome-go)
- [CLI-утилиты](https://github.com/agarrharr/awesome-cli-apps)
- [Self-hosted / Docker](https://github.com/awesome-selfhosted/awesome-selfhosted)
- [Безопасность](https://github.com/sbilly/awesome-security)

**Tier 2: Целевой поиск по GitHub**
- Библиотеки: `<task> language:<lang> stars:>100`
- MCP-серверы: `<tool> topic:mcp-server`
- Архитектурные референсы: `<domain> stars:>200`
- Нишевые домены: `awesome-<domain>` — паттерн **имени репо на GitHub** (не CLI-команда), например `awesome-mcp-server` → https://github.com/search?q=awesome-mcp-server&type=repositories. Либо `topic:awesome <domain>`

## 🛡️ Критерии проверки

Агент **отклоняет** кандидатов:
- ❌ Архивные / не поддерживаемые репозитории
- ❌ Без CI, без тестов или падающий CI
- ❌ Bus factor = 1 (один неактивный автор)
- ❌ Обязательная облачная телеметрия или авторизация
- ❌ Подозрительные скрипты `postinstall` / сборки
- ❌ Конфликты лицензий (например, GPL в MIT-проекте)
- ❌ Тяжёлые зависимости, не укладывающиеся в ваше железо

Агент **инспектирует**:
- ✅ `LICENSE`, `README.md`, `package.json` / `pyproject.toml` / `Cargo.toml`
- ✅ `.github/workflows` (статус CI, покрытие тестами)
- ✅ `CODEOWNERS` (bus factor)
- ✅ Коммиты за последние 30 дней (активность)
- ✅ Открытые issues (критические баги, feature-запросы)

**Окно активности (90 дней):** <30 дн. = активен · 30–90 дн. = сомнительный (проверьте перед выбором) · 6+ мес. = **Defer** (не отклонение)

## 📊 Формат вывода

Агент выдаёт стандартизированную таблицу сравнения:

| # | Кандидат | Лицензия | Стек | Активность / CI | Риски / Приватность | Вердикт |
|---|---|---|---|---|---|---|
| 1 | [owner/repo](https://github.com/owner/repo) | MIT | Python 3.11+ | Последний коммит: 2 дн. назад, CI зелёный | Локально, без телеметрии | **MVP pick** |
| 2 | [owner/repo](https://github.com/owner/repo) | Apache-2.0 | Node 18+ | Последний коммит: 1 нед. назад, 3 открытых критических issue | Облачная телеметрия | Fallback |
| 3 | [owner/repo](https://github.com/owner/repo) | GPL | Go 1.21 | Последний коммит: 6 мес. назад, неактивен | Конфликт лицензий | **Defer** |
| — | [owner/repo](https://github.com/owner/repo) | [лицензия] | [стек] | [активность] | [риски] | Also worth considering |

**Рекомендация:** «Установи #1, если [условие], иначе #2, если [условие]»

Для запросов «безопасен ли этот один репозиторий?» агент использует шаблон **вердикта для одного репозитория**:

| Сигнал | Вывод |
|---|---|
| License | [SPDX + примечание в 1 строку] |
| Activity | [последний коммит, периодичность релизов] |
| Bus factor | [n контрибьюторов за последние 90 дн.] |
| CI / тесты | [workflows, покрытие] |
| Ключевые риски | [телеметрия, postinstall, lock-in] |
| Production-safe? | **Да / Нет / Defer** + причина в 1 строку |

**HARD STOP:** без явного одобрения пользователя не выполняются ни установка, ни прогон проверки, ни `--dry-run`-зонды.

> **Примечание:** если ваш агентский клиент работает в режиме авто-одобрения (auto-approve), HARD STOP носит лишь рекомендательный характер — принудительное исполнение ложится на слой разрешений инструментов клиента (ask/deny).

## ❓ FAQ

**В: Что делать, если ни один OSS не подходит под требования?**
О: Агент объяснит, почему кандидаты отклонены, и предложит либо минимальную кастомную реализацию, либо проверенную non-OSS/API альтернативу.

**В: Можно ли пропустить сравнение и сразу установить лучшего кандидата?**
О: Нет. Агент исполняет HARD STOP — каждую команду необходимо явно утвердить перед запуском.

**В: Работает ли скилл офлайн?**
О: Н��т. Требуется доступ в сеть к GitHub и кураторским каталогам.

**В: Можно ли настроить каталог awesome-листов?**
О: Да. Отредактируйте `skills/find-github-oss/SKILL.md`, чтобы добавить/убрать URL каталогов или квалификаторы поиска.

## 🚀 Установка

Локально в проект (рекомендуется):

```bash
npx skills add retvil/find-github-oss --skill find-github-oss
```

## 🤝 Вклад

- Баги / фичи — через [GitHub Issues](https://github.com/retvil/find-github-oss/issues)
- Переводы — в `docs/README.<lang>.md` и `docs/CHANGELOG.<lang>.md`
- Предложения по новым каталогам awesome-листов и критериям проверки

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

