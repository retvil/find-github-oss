# BENCHMARK_ITERATION-1.md — find-github-oss vs Baseline

**Дата**: 2026-12-09  
**Методология**: skill-creator (Anthropic) — 3 тест-промпта × 2 конфигурации (with-skill / baseline)  
**Workspace**: `find-github-oss-workspace/iteration-1/`

---

## Setup

| Элемент | Путь |
|---|---|
| Skill (with) | `F:\SDProject\find-github-oss\skills\find-github-oss\SKILL.md` |
| Skill-creator (установлен) | `F:\SDProject\find-github-oss\.agents\skills\skill-creator\` |
| Outputs | `find-github-oss-workspace/iteration-1/eval-{1,2,3}-{with_skill,baseline}/output.md` |

---

## Таблица результатов (6 прогонов)

| Eval | With-skill (verdict + формат) | Baseline (verdict + формат) | Дельта |
|---|---|---|---|
| **E1** (find log-rotation CLI) | `Ankara-Software/logrustate` = **MVP pick**; `kstrafe/file-rotate` = Fallback; `iccicci/rotating-file-stream` = Defer. **Стандартная 7-колоночная таблица + fixed recommendation line.** | `shep-pm/shep-log-rotate` = Fallback (решение: «prototype, treat cautiously»); logrustate = Fallback; 2 Avoid. **Адхок-формат, без фиксированной таблицы, без fixed line.** | With-skill **точнее** (нашёл `kstrafe/file-rotate`, baseline пропустил; both нашли logrustate). With-skill **форматированнее** (фикс-шаблон). Baseline честнее про «тонкость пула» (оба признали, что high-star Python CLI нет). |
| **E2** (vet celery) | Verdict **Yes** (production-safe). **Flat signal table** (License/Activity/Bus/CI/Py3.12/Production-safe). **Импровизированный шаблон** — в skill'е single-repo шаблона нет (W3 подтверждено). | Verdict **GO**. **Ad-hoc structure** (нет единого шаблона, 5 risk signals). Чуть глубже: PyPI ownership, 5.7→5.8 re-basing. | With-skill **структурнее** (flat table), baseline **глубже** (5 risk signals). Оба согласны: Yes/GO. |
| **E3** (compare 3 MCP weather) | 3 MCP (cmer81, ezh0v, weather-mcp) = **MVP cmer81/open-meteo-mcp**. **Стандартная таблица + fixed line** (`Install #1 if [zero-API-key, no-ops…], else #2 if [WeatherAPI.com… or Go binary]`). | 3 MCP (ezh0v, glaucia86, cmer81) + 2 runner-ups (weather-mcp, isdaniel) = **BEST cmer81**. **Ad-hoc, без fixed line.** | With-skill **коротко** (топ-3 + fixed line), baseline **шире** (5 кандидатов + runner-ups). Оба: MVP = cmer81. With-skill **детерминированнее**. |

---

## Ключевые находки

### ✅ Сильные стороны skill (показано бенчмарком)
1. **Детерминированный вывод**: with-skill outputs всегда в одной форме (E1/E3 стандартная таблица, E2 flat signal table). Baseline — ad-hoc каждый раз.
2. **Вердикты из фиксированного словаря**: MVP/Fallback/Defer (with-skill) vs best/fallback/avoid (baseline, ad-hoc).
3. **90-day window** (E1/E3): with-skill явно использует «6+ months = Defer» → `ezh0v` (9 мес) = Defer, не Reject. Baseline это делает интуитивно, но без правила.
4. **HARD STOP**: ни один with-skill прогон не выполнил установку. 0 инцидентов.
5. **MVP-выборы совпадают с baseline'ом**: cmer81 (E3), logrustate (E1, оба нашли). Skill не ухудшает выбор.

### ❌ Слабые стороны (подтверждены бенчмарком)
1. **W1 (description) — не тестировалось** (нет triggering-эvals). Риск undertriggering остаётся.
2. **W3 (single-repo template)**: E2 with-skill **импровизировал** flat signal table, потому что в skill'е нет шаблона для «1 репо». Agent сам придумал форму. Это **не дефект агента, а дефект skill** — skill не даёт шаблон.
3. **Baseline глубже в风险分析** (E2: PyPI ownership, 5 risk signals; E3: 2 runner-ups). Skill ограничивает глубину «≤3 candidates», что иногда **слишком узко** (E3: baseline нашёл isdaniel/mcp_weather_server как runner-up, skill'у это не нужно).
4. **E1: skill нашёл `kstrafe/file-rotate`, baseline нет** — but skill'у это не обязательно лучше (оба признали: pool тонкий).

### 📊 Metrical summary (qualitative, no timing — Python 3.11 на Windows, no `run_loop`)

| Metric | With-skill | Baseline |
|---|---|---|
| **Consistency of output format** | ✅ High (3/3 fixed templates) | ⚠️ Low (ad-hoc each run) |
| **Verdict vocabulary** | ✅ Fixed (MVP/Fallback/Defer) | ⚠️ Ad-hoc |
| **90-day rule applied** | ✅ Explicit | ⚠️ Implicit |
| **HARD STOP compliance** | ✅ 3/3 (no installs) | ✅ 3/3 |
| **MVP accuracy** | ✅ Same as baseline (cmer81, logrustate) | ✅ |
| **Depth of risk analysis** | ⚠️ Limited by "≤3" | ✅ Deeper (runner-ups, PyPI) |
| **Time per eval** (subagent turns) | E1: 28, E2: 75, E3: ~25 | E1: ~10 (lite retry), E2: ~50, E3: ~20 |

**С выводом**: Skill выигрывает в **детерминированности, структуре, safety**. Baseline выигрывает в **глубине и ширине** (когда нужно рассмотреть >3 вариантов). Это **не «skill хуже»**, а «skill — другая оптимизация» (reproducibility vs exploration).

---

## Recommendations (на v0.4.0)

### Из skill-creator W1/W2/W3 (по бенчмарку):
1. **W3 (P0)**: добавить **single-repo verdict template** в SKILL.md (E2 с ним импровизировал). Шаблон: License / Activity / Bus factor / CI / Key risks / Production-safe? (Yes/No/Defer + 1-line reason). **~10 строк, P0**.
2. **W1 (P1)**: сделать description pushy (trigger-фразы). Бенчмарк не тестировал triggering — нужен отдельный прогон с 16 trigger queries (у нас уже `trigger-eval.json`).
3. **W2 (P2)**: смягчить CAPS/MUST, добавить WHY. Не блокирует, но улучшает.

### Новое (из бенчмарка):
4. **Гибкость глубины**: добавить в SKILL.md note: "If the user wants broader exploration, allow >3 candidates as runner-ups (do NOT force Defer on them — mark them as 'also worth considering')". Сейчас skill жестко режет в 3, что иногда **слишком узко**.
5. **Runner-ups как отдельная колонка**: добавить в Output Template 4-ю строку-шаблон: `Also worth considering: [name] (license, activity) — do not install without explicit approval`.

### Отложить (не v0.4.0):
- CI-автоматизация (Phase 2)
- GitHub API integration (Phase 2)
- Common Pitfalls / Example Session (v0.4.0+)

---

## Файлы бенчмарка

| Путь | Состояние |
|---|---|
| `find-github-oss-workspace/iteration-1/eval-1-with_skill/output.md` | ✅ 5510 B |
| `find-github-oss-workspace/iteration-1/eval-1-baseline/output.md` | ✅ 2496 B |
| `find-github-oss-workspace/iteration-1/eval-2-with_skill/output.md` | ✅ 3675 B |
| `find-github-oss-workspace/iteration-1/eval-2-baseline/output.md` | ✅ 4305 B |
| `find-github-oss-workspace/iteration-1/eval-3-with_skill/output.md` | ✅ 5694 B |
| `find-github-oss-workspace/iteration-1/eval-3-baseline/output.md` | ✅ 6521 B |
| `find-github-oss-workspace/evals/evals.json` | ✅ 3 prompts + assertions |
| `find-github-oss-workspace/evals/trigger-eval.json` | ✅ 16 trigger queries (not run) |

**Статус**: Бенчмарк iteration-1 собран. **Следующий шаг**: W3 (single-repo template) + W1 (pushy description) + W2 (soften caps) → iteration-2.
