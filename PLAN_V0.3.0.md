# PLAN_V0.3.0.md — "Precision & Consistency" (финальная версия)

**Дата**: 2026-12-09  
**Версия**: v0.2.0 → v0.3.0  
**Статус**: Согласовано (5 правок)

---

## Цель

v0.3.0 — **починка недочётов v0.2.0 без новых фич**. После релиза скилл будет:
- **Последовательным**: SKILL.md и 12 README без противоречий
- **Ясным**: агент точно знает, как искать awesome-list и что делать в edge cases
- **Безопаснее**: HARD STOP учитывает auto-approve клиентов
- **Чистым**: без артефактов-мусора (ZIP, отчёты)

**Эффект**: более точный, без противоречий, безопаснее.

---

## 5 одобренных правок

### P1. Синхронизация SKILL.md ↔ README (6 месяцев без коммита)
- **Проблема**: SKILL.md говорит "6 мес = мёртвый, отклоняй", README говорит "6 мес = отложить (Defer)" — противоречие.
- **Правка**: выбрать **Defer** (мягче, соответствует README). Поправить SKILL.md: "6+ months without commit → mark as **Defer**, not reject".
- **Файлы**: `skills/find-github-oss/SKILL.md` (строка ~66) + 12 README (Output Template пример, строка ~82).

### P2. Уточнение поиска `awesome-<domain>`
- **Проблема**: агент не понимает, что `awesome-<domain>` — это имя репо на GitHub, не CLI-команда.
- **Правка**: добавить пример:  
  > "If no catalog covers the task, search GitHub for a repo named `awesome-<domain>` (e.g., `awesome-mcp-server` → https://github.com/search?q=awesome-mcp-server&type=repositories). This is a **repo-name pattern**, not a CLI command."
- **Файлы**: `skills/find-github-oss/SKILL.md` (строка ~45) + 12 README (секция "Search Strategy").

### P3. HARD STOP в режиме auto-approve
- **Проблема**: если клиент в режиме auto-approve, агент **не спросит** и запустит forbidden-команду.
- **Правка**: добавить примечание:  
  > "If your agent client is in auto-approve mode, this HARD STOP is **advisory only**. The agent will not ask for confirmation. You are responsible for manually verifying that no forbidden command was executed."
- **Файлы**: `skills/find-github-oss/SKILL.md` (секция HARD STOP, строка ~104) + 12 README (секция "HARD STOP").

### P4. `mimo.exe` — оставляем (не удалять)
- **Решение пользователя**: `mimo.exe` — **рабочий файл для ИИ-сессий**, не мусор.
- **Действие**: **ничего не делать**. `mimo.exe` уже в `.gitignore`, в ZIP не попал (33 KB text-only), в git-историю не попадает.
- **Примечание в плане**: "mimo.exe is a working file for AI sessions. It is gitignored, not part of the skill, and not included in release artifacts. **Do not delete.**"

### P5. ZIP в Release v0.2.0 — не прикладывать
- **Проблема**: ZIP (33 KB, text-only) — это дублирование того, что GitHub уже даёт как "Source ZIP". Для markdown-only скилла это шум.
- **Правка**: **не прикладывать ZIP** к Release v0.2.0. Удалить `find-github-oss-v0.2.0.zip` из каталога (останется в .gitignore).
- **Файлы**: удаление `find-github-oss-v0.2.0.zip` + проверка, что Release v0.2.0 без ассетов.

---

## Что НЕ делаем (явные отлагательства)

| Элемент | Причина | Когда |
|---|---|---|
| GitHub API / `gh CLI` | Phase 2, не v0.3.0 | v0.4.0+ |
| JSON-кэш awesome-list | Phase 2, не v0.3.0 | v0.4.0+ |
| MCP server обёртка | Phase 4, future product | v0.5.0+ |
| CONTRIBUTING.md (12 локалей) | EN-only в v0.3.0, 11 локалей = Phase 2 | Phase 2 |
| CI-автоматизация 12 языков | Phase 2 | Phase 2 |
| Common Pitfalls / Example Session | v0.4.0 опц. | v0.4.0 |

---

## Effort (пересчитанный)

| Задача | Время |
|---|---|
| P1 (SKILL.md + 12 README) | 20 мин |
| P2 (SKILL.md + 12 README) | 15 мин |
| P3 (SKILL.md + 12 README) | 15 мин |
| P4 (ничего, только пометка) | 0 мин |
| P5 (удалить ZIP + проверить Release) | 5 мин |
| Commit + тег v0.3.0 + Release | 10 мин |
| **Итого** | **~65 мин** |

---

## Критерии готовности v0.3.0

- [ ] P1: "6 мес = Defer" в SKILL.md и всех 12 README
- [ ] P2: пример `awesome-<domain>` → GitHub search URL в SKILL.md и 12 README
- [ ] P3: примечание про auto-approve в SKILL.md и 12 README
- [ ] P4: `mimo.exe` на месте, в .gitignore, помечен в плане как "рабочий файл, не удалять"
- [ ] P5: `find-github-oss-v0.2.0.zip` удалён из каталога, Release v0.2.0 без ассетов
- [ ] Commit + тег `v0.3.0` + GitHub Release

---

## Статус

✅ **Согласовано**: все 5 правок одобрены пользователем.  
📝 **Готово к имплементации**.
