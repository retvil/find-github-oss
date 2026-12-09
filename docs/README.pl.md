# 🔎 find-github-oss

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-find--github--oss-blue)](../skills/find-github-oss/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**Skill dla agenta AI: wyszukiwanie, weryfikacja w kodzie i porównywanie open-source repozytoriów GitHub (bibliotek, narzędzi CLI, serwerów MCP i referencji architektonicznych) bez ślepego ufania gwiazdkom.**

[🇬🇧 English](../README.md) | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.uk.md) | [🇰🇿 Қазақша](README.kk.md) | [🇩🇪 Deutsch](README.de.md) | [🇫🇷 Français](README.fr.md) | [🇪🇸 Español](README.es.md) | [🇯🇵 日本語](README.ja.md) | **[🇵🇱 Polski](README.pl.md)** | [🇹🇷 Türkçe](README.tr.md) | [🇨🇳 中文](README.zh.md) | [🇹🇼 繁體中文](README.zh-TW.md)

## ✨ Co robi

- ⚡ **TL;DR i Decision Framework:** szybki 5-etapowy workflow + jasna macierzysta mapowanie zadań użytkownika na kanały wyszukiwania i kwalifikatory GitHub.
- 🎯 **Kontekst projektu i Edge Cases:** najpierw sprawdza manifesty; obsługuje nazwane repozytoria (tylko weryfikacja), projekty wrażliwe na prywatność i ciężkie zależności.
- 🔍 **Kuratowane listy awesome i dynamiczne wyszukiwanie:** bezpośrednie linki do 10 kluczowych katalogów + wyszukiwanie `awesome-<domain>`.
- 🧪 **Weryfikacja kodu:** bada manifesty, testy/CI, współczynnik busa, lock-in i ukryte pułapki (telemetria, skrypty `postinstall`).
- 🛑 **Zestandaryzowany format wyjścia i HARD STOP:** wypiera deterministyczną tabelę porównania (**MVP pick**, **Fallback**, **Defer** + opcjonalni runner-ups „Also worth considering") i blokuje instalacje, uruchomienia weryfikacyjne i sondy `--dry-run` bez wyraźnej zgody.
- 📋 **Werdykt dla pojedynczego repo:** dedykowany szablon (License / Activity / Bus factor / CI / Risks / Production-safe?) dla zapytań „czy to repo jest bezpieczne?".
- 🚀 **Silniejsze wyzwalanie:** opis zawiera jawne frazy-wyzwalacze, by zmniejszyć niedowywoływanie.

## 📖 Jak używać

Zainstaluj skill, a następnie poproś agenta o znalezienie lub porównanie rozwiązań open-source:

```
"Znajdź najlepszy OSS do rozproszonych kolejek zadań w Pythonie"
"Czy ten repozytorium GitHub jest bezpieczny w produkcji? <URL>"
"Porównaj Celery vs RQ vs Dramatiq — MVP pick / Fallback / Defer"
"Która alternatywa self-hosted do naszego dashboardu SaaS powinienem użyć?"
```

Agent:
1. Sprawdza manifesty Twojego projektu, aby uniknąć konfliktów.
2. Szuka w kuratowanych listach awesome + GitHub.
3. Weryfikacja: współczynnik busa, CI, telemetria, pułapki `postinstall`.
4. Wypiera zestandaryzowaną tabelę porównania.
5. **STOP** — żadna instalacja bez Twojej wyraźnej zgody.

## 🔍 Strategia wyszukiwania

Skill wykorzystuje podejście dwupiętrowe:

**Poziom 1: Katalogi kuratowane (10 list awesome)**
- [Awesome meta-księga](https://github.com/sindresorhus/awesome) — odkrywaj listy domenowe
- [Serwery MCP](https://github.com/punkpeye/awesome-mcp-servers)
- [Publiczne API](https://github.com/public-apis/public-apis)
- [Build-your-own-x](https://github.com/codecrafters-io/build-your-own-x)
- [Python](https://github.com/vinta/awesome-python)
- [Node.js / TS](https://github.com/sindresorhus/awesome-nodejs)
- [Go](https://github.com/avelino/awesome-go)
- [Narzędzia CLI](https://github.com/agarrharr/awesome-cli-apps)
- [Self-hosted / Docker](https://github.com/awesome-selfhosted/awesome-selfhosted)
- [Bezpieczeństwo](https://github.com/sbilly/awesome-security)

**Poziom 2: Celowe wyszukiwanie GitHub**
- Biblioteki: `<task> language:<lang> stars:>100`
- Serwery MCP: `<tool> topic:mcp-server`
- Referencje architektoniczne: `<domain> stars:>200`
- Nisze domenowe: `awesome-<domain>` — to **wzorzec nazwy repozytorium GitHub** (nie polecenie CLI), np. `awesome-mcp-server` → https://github.com/search?q=awesome-mcp-server&type=repositories. Albo `topic:awesome <domain>`

## 🛡️ Kryteria weryfikacji

Agent **odrzuca** kandydatów z:
- ❌ Zarchiwizowane / nieutrzymywane repozytoria
- ❌ Brak CI, brak testów lub nieudane CI
- ❌ Współczynnik busa = 1 (jedyny nieaktywny autor)
- ❌ Obowiązkowa telemetria chmurowa lub autoryzacja
- ❌ Podejrzane skrypty `postinstall` / build
- ❌ Konflikt licencji (np. GPL w projekcie MIT)
- ❌ Ciężkie zależności niezgodne z Twoim sprzętem

Agent **bada**:
- ✅ `LICENSE`, `README.md`, `package.json` / `pyproject.toml` / `Cargo.toml`
- ✅ `.github/workflows` (stan CI, pokrycie testami)
- ✅ `CODEOWNERS` (współczynnik busa)
- ✅ Commity z ostatnich 30 dni (aktywność)
- ✅ Otwarte zgłoszenia (krytyczne błędy, prośby o funkcje)

**Okno aktywności (90 dni):** <30 dni = aktywne · 30–90 dni = podejrzane (do weryfikacji przed wyborem) · 6+ mies. = **Defer** (nie odrzucenie)

## 📊 Format wyjścia

Agent wypiera zestandaryzowaną tabelę porównania:

| # | Kandydat | Licencja | Stos | Aktywność / CI | Ryzyka / Prywatność | Werdykt |
|---|---|---|---|---|---|---|
| 1 | [owner/repo](https://github.com/owner/repo) | MIT | Python 3.11+ | Ostatni commit: 2 dni temu, CI zielone | Tylko lokalnie, bez telemetrii | **MVP pick** |
| 2 | [owner/repo](https://github.com/owner/repo) | Apache-2.0 | Node 18+ | Ostatni commit: 1 tydzień temu, 3 otwarte krytyczne zgłoszenia | Telemetria chmurowa | Fallback |
| 3 | [owner/repo](https://github.com/owner/repo) | GPL | Go 1.21 | Ostatni commit: 6 mies. temu, nieaktywne | Konflikt licencji | **Defer** |
| — | [owner/repo](https://github.com/owner/repo) | [licencja] | [stos] | [aktywność] | [ryzyka] | Also worth considering |

**Rekomendacja:** „Zainstaluj #1, jeśli [warunek], w przeciwnym razie #2, jeśli [warunek]"

Dla zapytań „czy to repo jest bezpieczne?", agent używa szablonu **werdyktu dla pojedynczego repo**:

| Sygnał | Wniosek |
|---|---|
| License | [SPDX + uwaga w 1 linii] |
| Activity | [ostatni commit, częstotliwość wydań] |
| Bus factor | [n współtwórców w 90 dni] |
| CI / testy | [workflow, pokrycie] |
| Kluczowe ryzyka | [telemetria, postinstall, lock-in] |
| Production-safe? | **Tak / Nie / Defer** + powód w 1 linii |

**HARD STOP:** Żadna instalacja, uruchomienie weryfikacyjne ani sonda `--dry-run` bez wyraźnej zgody użytkownika.

> **Uwaga:** jeśli klient agenta działa w trybie autozatwierdzania, HARD STOP ma charakter wyłącznie informacyjny — egzekucja należy do warstwy uprawnień narzędzi klienta (ask/deny).

## ❓ FAQ

**P: Co jeśli żaden OSS nie spełnia moich wymagań?**
O: Agent wyjaśni, dlaczego odrzucono kandydatów i zaproponuje albo minimalną niestandardową implementację, albo zweryfikowaną alternatywę non-OSS/API.

**P: Czy mogę pominąć porównanie i od razu zainstalować najlepszego kandydata?**
O: Nie. Agent wymusza HARD STOP — każde polecenie wymaga wyraźnej zgody przed uruchomieniem.

**P: Czy skill działa offline?**
O: Nie. Wymaga dostępu do sieci do GitHub i kuratowanych katalogów.

**P: Czy mogę dostosować katalog list awesome?**
O: Tak. Edytuj `skills/find-github-oss/SKILL.md`, aby dodać/usunąć URL-e katalogów lub kwalifikatory wyszukiwania.

## 🚀 Instalacja

Lokalnie w projekcie (zalecane):

```bash
npx skills add retvil/find-github-oss --skill find-github-oss
```

## 🤝 Wkład

- Zgłaszaj bugi / prośby o funkcje przez [GitHub Issues](https://github.com/retvil/find-github-oss/issues)
- Aportuj tłumaczenia do `docs/README.<lang>.md` i `docs/CHANGELOG.<lang>.md`
- Propozycje nowych katalogów list awesome lub kryteriów weryfikacji

## 💖 Autor i wsparcie

**Alex "Nod33Eset" Myasoedov** · [GitHub](https://github.com/retvil) · [sdinc.dev](https://sdinc.dev)

**Crypto:**

- ₿ BTC: `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON: `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20): `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20): `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL): `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 Licencja

MIT
