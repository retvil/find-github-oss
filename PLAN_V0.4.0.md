# PLAN_V0.4.0.md — "Completeness & Triggering"

**Дата**: 2026-12-09  
**Версия**: v0.3.0 → v0.4.0  
**Основание**: `BENCHMARK_ITERATION-1.md` (skill-creator methodology, 6 subagent-прогонов)  
**Статус**: Согласовано, готово к имплементации

---

## Итог ревью (что показал бенчмарк)

| Сильная сторона | Подтверждено |
|---|---|
| **Детерминированный вывод** | with-skill 3/3 в фиксированной форме, baseline ad-hoc |
| **MVP-выбор** | Совпадает с baseline (cmer81, logrustate) — skill не ухудшает |
| **HARD STOP** | 0 violations в 3 with-skill прогонах |
| **90-day rule** | Явно применяется в E1/E3 |

| Слабая сторона | Подтверждено |
|---|---|
| **W3 (single-repo template)** | E2 with-skill **импровизировал** flat-таблицу — в skill'е её нет |
| **W1 (description pushy)** | Не тестировалось, риск undertriggering |
| **G1 (гибкость >3)** | E3 baseline рассмотрел 5, skill'у жёстко 3 |
| **W2 (CAPS/MUST)** | 5 мест рычит, мало WHY |

---

## 4 правки v0.4.0

### P0: W3 — Single-repo verdict template (~10 строк)
**Почему**: E2 (vetting Celery) — with-skill агент **придумал свой шаблон**, потому что в skill'е нет формы для «один репозиторий». Каждый прогон «vetting-only» будет разным.

**Что**: В SKILL.md `### 4.1 Single-Repo Verdict`:
```
License / Activity / Bus factor / CI / Key risks / Production-safe? (Yes/No/Defer + 1-line reason)
```

---

### P1: W1 — Pushy description (1 строка)
**Почему**: skill-creator: «description должен быть pushy, чтобы бороться с undertriggering». Сейчас description описывает «что делает», но не даёт **триггер-фраз**. Если пользователь скажет «какой OSS выбрать?», скилл может не сработать.

**Что**: В frontmatter `description` добавить:
```
Use when the user asks to find, vet, or compare an OSS GitHub repo / library / CLI / MCP server, or asks which OSS tool fits a task. Also triggers on "is this repo safe for prod?" / "compare 3 OSS options for X" / "best OSS for <domain>".
```

---

### P1: G1 — Runner-ups (гибкость >3) (~3 строки)
**Почему**: E3 baseline рассмотрел **5** MCP-серверов (включая 2 runner-up), наш скилл **жёстко порезал на 3** и отбросил `isdaniel/mcp_weather_server`. Скилл оптимизирован под детерминированность (ровно 3 → MVP/Fallback/Defer), но иногда пользователю нужно **увидеть шире**.

**Что**: В SKILL.md `### 4. Compare` добавить 4-ю строку-шаблон + примечание:
```
| — | [owner/repo] | [license] | [stack] | [activity] | [risks] | Also worth considering |
```
«If the user wants a broader view (>3 candidates), you may add 1–2 extra rows marked as "Also worth considering" (do NOT force Defer on them).»

---

### P2: W2 — WHY вместо CAPS (~10 мин, не блокирует)
**Почему**: skill-creator: «объяснять WHY, а не рычать заглавными». CAPS-команды (`HARD STOP`, `FORBIDDEN`, `Do NOT assume`) — **сигнал неуверенности автора**, не жёсткое ограничение.

**Что**: Смягчить 4–5 мест:
- `### 3. Strict Filtering (Do Not Trust Star Counts Blindly)` → `### 3. Strict Filtering (Why: Star Counts Lie)` + пояснение «A high star count does not guarantee maintenance...»
- `3.2 Do NOT assume` → «Heavy deps have real VRAM/CPU costs; ask the user because "works on my machine" ≠ "works on target host"»
- `5. HARD STOP` — **оставить CAPS** (это safety gate, не стиль)
- `Do not use for agent skills` → переформулировать в позитив: «When the target is an agent skill, defer to `npx skills find` / `find-skills`»

---

## Effort v0.4.0
| Задача | Время |
|---|---|
| W3 (single-repo template) | 15 мин |
| W1 (pushy description) | 5 мин |
| G1 (runner-ups) | 5 мин |
| W2 (WHY-not-CAPS) | 15 мин |
| Commit + тег v0.4.0 + Release | 10 мин |
| **Итого** | **~50 мин** (только SKILL.md, без 12 README) |

---

## Что НЕ делать (явные отлагательства)
- ❌ 12 README — не обновлять до v0.4.0 (SKILL.md сам по себе)
- ❌ Trigger-эвал (16 query) — отдельный прогон, после v0.4.0
- ❌ Common Pitfalls / Example Session — v0.4.0+
- ❌ CI / GitHub API — Phase 2

---

## Критерии готовности v0.4.0
- [ ] W3: Single-repo verdict template в SKILL.md
- [ ] W1: Pushy description в frontmatter
- [ ] G1: Runner-ups строка в Output Template
- [ ] W2: 4–5 мест CAPS → WHY
- [ ] Commit + тег `v0.4.0` + GitHub Release

---

## Следующий шаг (после v0.4.0)
- **iteration-2**: повторный прогон 3 тест-промпта (E1/E2/E3) — убедиться, что:
  - W3 больше не импровизируется (E2)
  - G1 даёт runner-ups (E3)
  - W1 триггерит на 16 query (новый прогон)
