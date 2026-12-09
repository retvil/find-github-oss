# PLAN_V0.3.0.md

**Дата**: 2026-04-09  
**Версия**: v0.2.0 → v0.3.0  
**Статус**: Готово к согласованию

---

## Итог финальной ревизии v0.2.0 (аудит general-18)

| Секция | Балл | Статус |
|---|---|---|
| SKILL.md (структура, safety) | 7.5/10 | 6 пробелов (неоднозначности) |
| README + 11 локалей | 7/10 | Дефекты в ru, kk (исправлены ✅) |
| CHANGELOG × 12 | 8/10 | Не строгий Keep a Changelog |
| Гигиена репо | 4/10 | `.gitignore` untracked, ZIP, 6 отчётов (исправлено ✅) |
| Готовность к использованию | 7/10 | Работает, но есть неоднозначности |

**Быстрые правки (уже сделаны)**: ✅ `.gitignore` закоммичен (+ `*.zip`, 6 отчётов), ✅ дефекты в `README.ru.md` и `README.kk.md` исправлены.

---

## v0.3.0 — "Precision & Consistency"

Цель: закрыть пробелы точности в SKILL.md, привести CHANGELOG в норму, решить вопрос артефактов.

### 1. Точность SKILL.md (6 правок, ~30 мин)

| # | Пробел (file:line) | Правка |
|---|---|---|
| P1 | `SKILL.md:21` — исключение для agent skills сформулировано как негатив | Переформулировать: "If the task is to find an agent skill → **stop, refer to `find-skills`**" |
| P2 | `SKILL.md:45` — как выполнить `awesome-<domain>` поиск (web UI / CLI / headless) | Уточнить: "This is a GitHub repo name pattern (search 'awesome-<domain>' on GitHub), not a CLI command" |
| P3 | `SKILL.md:66` — "recent meaningful commits" не определён | Зафиксировать окно: **90 дней** для activity-оценки (30 дней = подозрительно, 6+ мес. = unmaintained) |
| P4 | `SKILL.md:68` — lock-in субъективен | Метрики: (a) размер API-поверхности, (b) количество lock-in конфигов/форматов данных, (c) effort замены на аналог (1 д / 1 нед / 1 мес+) |
| P5 | `SKILL.md:92-95` — список FORBIDDEN неполный | Дополнить: `cargo build`, `go test`, `python -m pip install --dry-run`, `bun add`, `yarn add` — или сформулировать как правило: "Any command that executes third-party code, writes to project files, or fetches+runs a package" |
| P6 | `SKILL.md:104` — не проверено, что confirmation не auto-approve | Добавить: "If the agent client has auto-approve enabled, ask the user to verify manually — the skill cannot detect auto-approve" |

### 2. Keep a Changelog (12 файлов, ~40 мин)

| # | Правка | Детали |
|---|---|---|
| C1 | Подзаголовки `### Added` / `### Changed` / `### Fixed` | Во всех 12 CHANGELOG (EN + 11) для всех 7 версий |
| C2 | Footer link-refs | `*[0.2.0]: https://github.com/retvil/find-github-oss/compare/v0.1.5...v0.2.0` (для всех версий) + ссылки на Keep a Changelog и SemVer |
| C3 | Badge `sort=date` → `sort=semver` | Все 12 файлов |

### 3. Артефакты и гигиена (~15 мин)

| # | Действие | Детали |
|---|---|---|
| A1 | Удалить `find-github-oss-v0.2.0.zip` из рабочего каталога | В .gitignore; ZIP в GitHub Release (attach) вместо репо |
| A2 | Приложить ZIP к GitHub Release v0.2.0 | Через API (token есть) |
| A3 | Дублирующий коммит v0.1.1 (`21666b6` + `273f370`) | Проверить, куда указывает тег `v0.1.1`; пометить в ревью как исторический артефакт (не чинить историю) |
| A4 | `mimo.exe` | Уже в .gitignore ✅; опц.: удалить из каталога (рабочий файл сессии, не проекта) |

### 4. Опционально (если время)

- **Q1**: `CONTRIBUTING.md` (отдельный файл, 5 строк, EN + 11 локалей) — Low
- **Q2**: CI-чек синхронизации 12 языков (Phase 2, не v0.3.0) — отложить
- **Q3**: `docs/pitfalls.md` (Common Pitfalls, 10 строк) — отложить в v0.4.0

### Итого effort v0.3.0
- Обязательное: 1 + 2 + 3 = **~85 мин**
- Опциональное: +30 мин

---

## Что НЕ входит в v0.3.0 (явные отлагательства)

- ❌ GitHub API / `gh CLI` (Phase 2)
- ❌ JSON-кэш awesome-list (Phase 2)
- ❌ MCP server обёртка (Phase 4)
- ❌ Common Pitfalls / Example Session (v0.4.0 опц.)
- ❌ CI для мультиязычной синхронизации (Phase 2)

---

## Критерии готовности v0.3.0

- [ ] 6 правок точности в SKILL.md (P1–P6)
- [ ] Keep a Changelog формат во всех 12 CHANGELOG (C1–C3)
- [ ] Артефакты: ZIP из каталога, приложен к Release v0.2.0 (A1–A3)
- [ ] Коммит + тег + Release `v0.3.0`
- [ ] Все 11 локалей синхронизированы с EN

---

## Решения на согласование

1. **Согласован план v0.3.0?** (85 мин обязательного)
2. **P5**: полный список команд или правило-категория (рекомендую: правило + примеры)?
3. **C2**: link-refs для всех 7 версий или только v0.2.0+?
4. **A4**: удалить `mimo.exe` из каталога или оставить (рабочий файл)?
