# PLAN_V0.3.0_REVIEW.md — Кросс-ревью плана v0.3.0 (8 моделей)

**Дата**: 2026-12-09  
**Оригинал**: `PLAN_V0.3.0.md`  
**Ревьюеры**: 8 параллельных агентов (ultra ×2, standard ×3, lite, deep ×2)  
**Статус**: Готово, консенсус «Править план (не переделывать)»

---

## 1. Вердикты

| # | Ревьюер (perspective) | Вердикт |
|---|---|---|
| 1 | Критический анализ (deep) | **Править** — каркас сильный, но 5–6 правок нужно добить |
| 2 | Практичный (12 локалей) | **Часть** — C1–C3 = часть, P* = всё, теговый баг v0.1.1–v0.1.3 |
| 3 | Ultra-scan (lite) | **Готово** (13/13 pass) — но A4 мёртвый пункт, C2-Q3 незакрыт |
| 4 | Fresh-eyes (independent) | **Принять с правками** — де-синк SKILL↔README, P5 read≠execute |
| 5 | Security | **2 High** — P6 advisory-only, A2 ZIP-свежесть; PAT чист ✅ |
| 6 | Deep critical (ultra) | **Переделать** — P5 не решён, C-объём ×2, A2 безоснователен |
| 7 | Practical (standard) | **Часть** — RISK: C2 404, P4 не покрывает MCP, теговый баг |
| 8 | Deep (ultra #2) | **Revise** — 3 фактические ошибки, scope bloat 12×, P0 date bug |

**Консенсус**: каркас плана правильный (точные file:line, осознанные отлагательства), но **неполон по последствиям**: README-sync ×12 не оценён, Keep a Changelog объём ×2–6 завышен (или занижен, зависит от интерпретации), P5/P6 формулировки не работают, теговые дефекты не в плане.

---

## 2. Подтверждённые факты (git-аудит)

| Факт | Проверено | Влияние на план |
|---|---|---|
| **Текущая дата = 2026-12-09** | `Get-Date` | **P0: план датирован 2026-04-09 — баг даты повторится** в v0.3.0 блоке, если не поправить |
| **ZIP = 33 540 байт (33 KB), text-only** | `Get-Item` + распаковка | Аргумент «49 MB с бинарником в Release» **опровергнут**: `mimo.exe` в ZIP **не попал** (.gitignore сработал). RISK 3 (general-22/25) снят |
| **Тег v0.1.3 → `21666b6` (dub-коммит "release v0.1.1")** | `git rev-list` | **План описал дефект неверно** (сказал "дубль v0.1.1"), а реально: **v0.1.3 стоит на чужом коммите**, diff `v0.1.2..v0.1.3` = `21666b6` (пустой range) → **C2 link-ref `compare/v0.1.2...v0.1.3` битый** |
| **Дубль `21666b6` + `273f370` ("release v0.1.1")** | `git log` | Не чинить историю (plan A3 ✅), но **v0.1.1–v0.1.3 не использовать в link-refs** |
| **Тег v0.2.0 → `794489b` (docs-коммит)** | `git rev-list` | Дефект: v0.2.0 feat-коммит = `afc579a`. Tag не переделывать (published), но **v0.3.0 тег вешать на последний commit осознанно** (включая docs) |
| **6 отчётов ещё в каталоге** (FINAL_REVIEW.md и др.) | `Get-ChildItem *.md` | Быстрые правки (commit `eeebcf3`) **не закрыли**: .gitignore закоммичен, но файлы-отчёты не добавлены в .gitignore и не удалены → **A5 новый пункт** |
| **PAT `ghp_` отсутствует в .md и git-истории** | grep | ✅ Security-recommendation «ротация токена» не требуется |

---

## 3. Ключевые правки плана (консенсус 8 ревью)

### P-блок (SKILL.md) — формулировки не работают как в плане

| # | Проблема | Исправленная формулировка |
|---|---|---|
| **P1** | «stop, refer to find-skills» — логическая яма (кто принимает решение?) | "If the target is an agent skill (not an OSS repo/library/CLI/MCP server) → **out of scope**, defer to `npx skills find` or `find-skills`" |
| **P2** | Якорь `SKILL.md:45` неверный (паттерн `awesome-<domain>` живёт на :45, :58, :61) | Расширить Note на :61: "awesome-<domain> is a **GitHub repo-name pattern**, not a CLI. Example: `awesome-mcp-server` → https://github.com/search?q=awesome-mcp-server&type=repositories" |
| **P3** | Жёсткие пороги 90/30/6mo = false-positives (monorepo, tag-based release) | Эвристика с оговоркой: "<30d active / 30–90d suspect / 6–9m+ likely unmaintained. **Override with release dates** for tag/npm-publish repos. Record date+source in table" |
| **P4** | Метрики (a/b/c) дублируют друг друга + не покрывают MCP/self-hosted | 3 checkable-вопроса: "How many config files/data formats need migrating? Is API surface broad or narrow? Would replacement touch 1 file, a few, or the whole app?" + **N/A для vetting-only и arch reference** |
| **P5** | Полный список = whack-a-mole; чистое правило = нечитабельно | **Правило-категория + 5 примеров + read≠execute carve-out + "when in doubt → FORBIDDEN, ask"**: "FORBIDDEN: any command that (a) executes third-party code, (b) writes project files, (c) fetches+runs a package in the project env. Examples: `pip/npm/yarn/pnpm/bun/cargo add`, `npx <pkg>`, `docker run`, `go test`/`cargo build`, `git clone` (for running tests), `--dry-run` probes. **Read-only inspection (a≠execute) remains ALLOWED**" |
| **P6** | «skill cannot detect auto-approve» — wishful conditional; headless = no user | Двухслойный: "The enforcement boundary is the **client's tool-permission layer** (ask/deny on Bash), not this skill. In headless/auto-approve runs there is no user to verify — gate at the client layer. Before HARD STOP: if client auto-approves, re-state the exact command + effects before running" |

### C-блок (Keep a Changelog) — объём и стратегия

**Две стратегии на выбор** (консенсус — **Option A**):

| Стратегия | Объём | Risk |
|---|---|---|
| **A (pragmatic, рекомендуется)** | KAC format **с v0.3.0** (forward-only); 0.2.0/0.1.5 — ретрореформат (12 файлов); 0.1.0–0.1.4 — legacy (без link-refs, пометка "pre-KAC") | ~45 мин EN + ~15 мин × 11 локалей = **~3.5 h** |
| **B (полный ретро)** | KAC для всех 7 версий × 12 = 84 секций + 84 link-refs | **4–6 h** (translation QA), 12-кратная дрейф-поверхность без CI (Q2 отложен) |

**Что обязательно в обоих вариантах** (план их не упомянул):
- **C0 (новый)**: `## [Unreleased]` + KAC-preamble ("All notable changes...") + SemVer-ссылка — ядро KAC, **12 файлов**
- **C2**: link-refs **только валидные диапазоны** — после тегового аудита: `v0.1.5...v0.2.0` ✅; `v0.1.2...v0.1.3` ❌ (битый тег) → **не использовать v0.1.1–v0.1.3**
- **C3**: badge `sort=date` → `sort=semver` — тривиально (1 строка × 12), но **визуально ничего не меняет** (семантически — защита от RC-тегов). Делать попутно, не отдельным пунктом

### A-блок (артефакты) — исправления

| # | Было в плане | Стало (консенсус) |
|---|---|---|
| **A1** | Удалить ZIP | ✅ Удалить (1 мин, `Remove-Item`) |
| **A2** | Приложить ZIP к Release v0.2.0 | **Отменить**: markdown-only скилл, GitHub даёт Source ZIP; stale-артефакт v0.2.0 заморозит известное-худшее состояние. Если когда-нибудь ZIP в Release — **с SHA256** (DOC_STANDARDS §4) |
| **A3** | "Дубль v0.1.1 — не чинить" | **Переформулировать**: дефект = тег `v0.1.3` на dub-коммите v0.1.1. Не чинить историю, но **v0.1.1–v0.1.3 не использовать в link-refs** + footnote в release notes v0.3.0 |
| **A4** | "опц. удалить mimo.exe" | **Бинарное решение пользователя**: `mimo.exe` — рабочий файл ИИ-сессии (решение v0.2.0: **оставить**, в .gitignore ✅). Security-ревью рекомендовало удалить (High: unverified binary in release-facing dir), но это **не в scope v0.3.0** — решение за пользователем |
| **A5** (новый) | — | 6 рабочих отчётов в каталоге: **добавить в .gitignore** (уже частично) **ИЛИ** удалить/перенести в `docs/reviews/`. Закрыть быстро правки |

### R-блок (новый) — README-sync ×12

| # | Действие |
|---|---|
| **R1** | P3 (90d/6mo вердикт) → обновить Output Template example в **ВСЕХ 12 README** (EN:82 + 11 локалей :82): согласовать "6mo = Defer" (не skip) — иначе де-синк SKILL↔README |
| **R2** | P5 (FORBIDDEN правило) → обновить HARD STOP-описание 12 README (EN:15 + 11) на согласованный список |
| **R3** | P4 (lock-in метрики) → обновить Vetting Criteria секцию 12 README |

**Это самая большая скрытая работа плана**: +60–90 мин к "85 мин обязательного". Реальный effort v0.3.0 ≈ **150–180 мин**.

### Пропущенное (из ревью, добавить в план)

- **M1**: дата v0.3.0 = **2026-12-09** (текущая), не 2026-04-09 (баг плана)
- **M3**: минимальный manual sync-guard перед тегом: `git diff v0.2.0..HEAD --stat docs/` = 11 локалей с одинаковым line-delta к EN (5 мин, не CI)
- **M5**: критерий готовности «11 локалей синхронизированы» → переформулировать: "docs/CHANGELOG.*.md: идентичный список версий, идентичная структура badge/footer, 0.3.0 блок во всех 12"
- **M6**: Release body v0.3.0 по DOC_STANDARDS §4 (title = тег, 12 локализованных секций, Downloads+SHA256 только если есть бинарники)

---

## 4. Effort (пересчёт)

| Компонент | Время (консенсус) |
|---|---|
| P1–P6 (исправленные формулировки) | 35 мин |
| C0–C3 (Option A) | 50 мин (EN ~45 + 11 × ~5) |
| A1/A3/A5 (гигиена) | 10 мин |
| R1/R2/R3 (12 README sync) | 60–90 мин |
| M1/M3/M5/M6 (guard + release) | 15 мин |
| **Итого** | **~180 мин (3 h)** |

50% плана (приоритеты): P5-правило + P3 + P6-rewrite + A1/A5 + C0/C3 (Option A) + M1 = **~80 мин**, без R-блока.

---

## 5. Ответы на 4 вопроса согласования плана (по консенсусу)

1. **P5**: правило-категория + 5–6 примеров + read≠execute carve-out + "when in doubt → FORBIDDEN, ask" (не полный список — list rot)
2. **C2**: link-refs **только валидные диапазоны** (v0.1.5...v0.2.0; v0.1.1–v0.1.3 исключены из-за дефектного тега) + `## [Unreleased]`
3. **mimo.exe**: оставить (рабочий файл ИИ-сессии, в .gitignore) — security-рекомендация "удалить" не принята в v0.3.0
4. **A2 (ZIP в Release)**: отменить (markdown-only, GitHub даёт Source ZIP; при необходимости в будущем — только с SHA256)

---

## 6. Критерии готовности v0.3.0 (обновлённые)

- [ ] P1–P6 (исправленные формулировки) в SKILL.md
- [ ] C0–C3 (Option A): `## [Unreleased]` + KAC от v0.3.0, link-refs валидных диапазонов, badge `sort=semver`
- [ ] R1/R2/R3: 12 README синхронизированы с новым поведением
- [ ] A1/A5: ZIP и 6 отчётов из каталога (или в .gitignore), `git status` чистый
- [ ] M1: дата v0.3.0 = 2026-12-09
- [ ] M3: manual sync-guard (diff --stat 11 локалей)
- [ ] M6: Release body по DOC_STANDARDS §4
- [ ] Commit + тег v0.3.0 (на последний commit, осознанно включая docs) + Release

---

## 7. Что НЕ принимается из ревью (осознанно)

- ❌ «Удалить mimo.exe обязательно» (security) — решение пользователя: оставить
- ❌ «A2 приложить ZIP к Release v0.2.0» — отменено (все 5 ревью согласны: шум + stale-артефакт)
- ❌ «C-B полный ретро 7×12» — отложено (Option A = forward-only)
- ❌ «CONTRIBUTING.md 12 локалей» — EN-only в v0.3.0 (DOC_STANDARDS §6), 11 локалей = Phase 2
- ❌ «CI-чек 12 языков» — Phase 2 (M3 = manual guard, не CI)

---

**Статус**: Консенсус 8 моделей собран. План v0.3.0 = «Править» (не переделывать). Готово к решению пользователя по 4 вопросам + выбору Option A/B для C-блока.
