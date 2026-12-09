# 🔎 find-github-oss

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-find--github--oss-blue)](../skills/find-github-oss/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**Агентке арналған скилл: GitHub-тағы open-source репозиторийлерді (китапхана, CLI құралдары, MCP серверлері және архитектуралық сілтемелерді) жұлдыз санына тіпті сенбей іздеу, тексеру және салыстыру.**

[🇬🇧 English](../README.md) | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.uk.md) | **[🇰🇿 Қазақша](README.kk.md)** | [🇩🇪 Deutsch](README.de.md) | [🇫🇷 Français](README.fr.md) | [🇪🇸 Español](README.es.md) | [🇯🇵 日本語](README.ja.md) | [🇵🇱 Polski](README.pl.md) | [🇹🇷 Türkçe](README.tr.md) | [🇨🇳 中文](README.zh.md) | [🇹🇼 繁體中文](README.zh-TW.md)

## ✨ Не істейді

- ⚡ **TL;DR және Decision Framework:** жылдам 5-қадамды workflow және пайдаланушы тапсырмаларын іздеу арналары мен GitHub қалыптастырушыларына сәйкестендіретін анық матрица.
- 🎯 **Жоба контексті және Edge Cases:** алдымен манифесттерді тексереді; аталған репо (vetting-only), құпиялылыққа қатысты жобалар мен ауыр тәуелділіктерді қарайды.
- 🔍 **Кураторлы awesome-тізімдер және динамикалық іздеу:** 10 негізді каталогқа тікелей сілтеме + `awesome-<domain>` іздеу.
- 🧪 **Код деңгейіндегі тексеру:** манифесттер, тест/CI, bus factor, lock-in және жасырын тұзақтарды (телеметрия, `postinstall` скриптілері) тексереді.
- 🛑 **Стандартты шығыс және HARD STOP:** детерминдтелген салыстыру кестесін (**MVP pick**, **Fallback**, **Defer** + қосымша runner-ups «Also worth considering») шығарады және нақты рұқсатсыз орнату, тексеру орындау мен `--dry-run` зондтауды тоқтатады.
- 📋 **Бір репо үшін вердикт:** «бұл репо қауіпсіз бе?» деген сұрақтарға арналған өз бетінше шаблон (License / Activity / Bus factor / CI / Risks / Production-safe?).
- 🚀 **Нақтырақ триггерлер:** сипаттамада анық триггер-сөз тіркестері бар, аз триггерлеуді азайту үшін.

## 📖 Қалай қолдану керек

Скилді орнатыңыз, содан кейін агенттен open-source шешімдерді табу немесе салыстыруды сұраңыз:

```
"Python үшін таралған тапсырма кезектеріне ең жақсы OSS тап"
"Бұл GitHub репоситорийі продакшн үшін қауіпсіз бе? <URL>"
"Celery vs RQ vs Dramatiq — салыстыр: MVP pick / Fallback / Defer"
"Біздің SaaS дашбордымызға қандай self-hosted балама қолайлы?"
```

Агент:
1. Жабысқалықтардан аулақ болу үшін жоба манифесттеріңізді тексереді.
2. Кураторлы awesome-тізімдер + GitHub арқылы іздейді.
3. Тексереді: bus factor, CI, телеметрия, `postinstall` тұзақтары.
4. Стандартты салыстыру кестесін шығарады.
5. **STOP** — сіздің нақты рұқсатсыз орнату жүргізілмейді.

## 🔍 Іздеу стратегиясы

Скилл екі деңгейлі тәсіл қолданады:

**Tier 1: Кураторлы каталогтар (10 awesome-тізім)**
- [Awesome meta-index](https://github.com/sindresorhus/awesome) — сала бойынша тізімдерді табу
- [MCP серверлері](https://github.com/punkpeye/awesome-mcp-servers)
- [Жақпы API](https://github.com/public-apis/public-apis)
- [Build-your-own-x](https://github.com/codecrafters-io/build-your-own-x)
- [Python](https://github.com/vinta/awesome-python)
- [Node.js / TS](https://github.com/sindresorhus/awesome-nodejs)
- [Go](https://github.com/avelino/awesome-go)
- [CLI құралдары](https://github.com/agarrharr/awesome-cli-apps)
- [Self-hosted / Docker](https://github.com/awesome-selfhosted/awesome-selfhosted)
- [Қауіпсіздік](https://github.com/sbilly/awesome-security)

**Tier 2: Нұсқау GitHub іздеу**
- Кітапханалар: `<task> language:<lang> stars:>100`
- MCP серверлері: `<tool> topic:mcp-server`
- Архитектуралық сілтемелер: `<domain> stars:>200`
- Нишедік салалар: `awesome-<domain>` — GitHub-тағы **репо атының паттерні** (CLI-команда емес), мысалы `awesome-mcp-server` → https://github.com/search?q=awesome-mcp-server&type=repositories. Немесе `topic:awesome <domain>`

## 🛡️ Тексеру критерийлері

Агент кандидаттарды **тартады**:
- ❌ Архивтенген / қолдаусыз репозиторийлер
- ❌ CI-сіз, тестсіз немесе құлатылған CI
- ❌ Bus factor = 1 (жалғыз белсенді емес автор)
- ❌ Міндетті бұлт телеметриясы немесе аутентификация
- ❌ Шүкімді `postinstall` / құрастыру скриптілері
- ❌ Лицензия қақтығыстары (мысалы, MIT жобадағы GPL)
- ❌ Жұмыс орныңызға сыймайтын ауыр тәуекелдер

Агент **тексереді**:
- ✅ `LICENSE`, `README.md`, `package.json` / `pyproject.toml` / `Cargo.toml`
- ✅ `.github/workflows` (CI жағдайы, тест қамтуы)
- ✅ `CODEOWNERS` (bus factor)
- ✅ Соңғы 30 күннің commit-тері (белсенділік)
- ✅ Ашық issue-лар (маңызды қателер, мүмкіндік талаптары)

**Белсенділік терезесі (90 күн):** <30 күн = белсенді · 30–90 күн = шектендіріңіз (таңдамас бұрын тексеріңіз) · 6+ ай = **Defer** (тартастыру емес)

## 📊 Шығыс форматы

Агент стандартты салыстыру кестесін шығарады:

| # | Кандидат | Лицензия | Стек | Белсенділік / CI | Қауіптер / Құпиялылық | Вердикт |
|---|---|---|---|---|---|---|
| 1 | [owner/repo](https://github.com/owner/repo) | MIT | Python 3.11+ | Соңғы commit: 2 күн бұрын, CI жасыл | Жергілікті, телеметриясыз | **MVP pick** |
| 2 | [owner/repo](https://github.com/owner/repo) | Apache-2.0 | Node 18+ | Соңғы commit: 1 апта бұрын, 3 ашық маңызды issue | Бұлт телеметриясы | Fallback |
| 3 | [owner/repo](https://github.com/owner/repo) | GPL | Go 1.21 | Соңғы commit: 6 ай бұрын, белсенді емес | Лицензия қақтығысы | **Defer** |
| — | [owner/repo](https://github.com/owner/repo) | [лицензия] | [стек] | [белсенділік] | [қауіптер] | Also worth considering |

**Ұсыныс:** «Егер [шарт], онда #1 орнатамыз, жасас егер [шарт], онда #2»

«Бұл бір репо қауіпсіз бе?» сұрақтары үшін агент **бір репо вердиктін** үлгісін қолданады:

| Сигнал | Қорытынды |
|---|---|
| License | [SPDX + 1 жолдық ескерту] |
| Activity | [соңғы commit, релиз жиілігі] |
| Bus factor | [соңғы 90 күнде n контрибьютор] |
| CI / тесттер | [workflows, қамту] |
| Негізгі қауіптер | [телеметрия, postinstall, lock-in] |
| Production-safe? | **Иә / Жоқ / Defer** + 1 жол себеп |

**HARD STOP:** Пайдаланушының нақты рұқсатысыз орнату, тексеру орындау немесе `--dry-run` зондтау жасалмайды.

> **Ескерту:** Егер агенттік клиентіңіз auto-approve (автоматты мақұлдау) режимінде жұмыс істесе, HARD STOP тек кеңес беретін сипатта — орындалдыруды клиенттің құрал рұқсаттары қабаты (ask/deny) қадағалайды.

## ❓ FAQ

**С: Ешбір OSS талаптарға сәйкес келмесе не істеу керек?**
Ж: Агент кандидаттардың неге тартылғанын түсіндіреді және минималды өз құрылған шешімді немесе тексерілген non-OSS/API баламасын ұсынады.

**С: Салыстыруды өткізіп жіберіп, бірден ең жақсы кандидатты орната ала ма?**
Ж: Жоқ. Агент HARD STOP-ты орындайды — әр команда орындалғаннан бұрын нақты мақұлдау талап етіледі.

**С: Скилл офлайн жұмыс і��тей ме?**
Ж: Жоқ. GitHub және кураторлы каталогтарға қол жеткізу үшін интернет қажет.

**С: Awesome-тізімдер каталогын өзгерте ала ма?**
Ж: Иә. Каталог URL-дерін немесе іздеу қалыптастырушыларын қосу/жою үшін `skills/find-github-oss/SKILL.md` файлды өңдеңіз.

## 🚀 Орнату

Жобаға жергілікті орнату (үкім етіледі):

```bash
npx skills add retvil/find-github-oss --skill find-github-oss
```

## 🤝 Қатысу

- Қателерді / мүмкіндіктерді [GitHub Issues](https://github.com/retvil/find-github-oss/issues) арқылы хабарлаңыз
- Аудармаларды `docs/README.<lang>.md` және `docs/CHANGELOG.<lang>.md` файлдарына үлес қосыңыз
- Жаңа awesome-тізім каталогтарын немесе тексеру критерийлерін ұсыныңыз

## 💖 Автор және қолдау

**Alex "Nod33Eset" Myasoedov** · [GitHub](https://github.com/retvil) · [sdinc.dev](https://sdinc.dev)

**Crypto:**

- ₿ BTC: `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON: `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20): `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20): `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL): `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 Лицензия

MIT

