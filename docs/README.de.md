# 🔎 find-github-oss

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-find--github--oss-blue)](../skills/find-github-oss/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**Agent-Skill zum Suchen, Prüfen und Vergleichen von Open-Source-GitHub-Repos (Bibliotheken, CLI-Tools, MCP-Server und Architektur-Referenzen) – ohne blindes Vertrauen in Sternchen.**

[🇬🇧 English](../README.md) | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.uk.md) | [🇰🇿 Қазақша](README.kk.md) | **[🇩🇪 Deutsch](README.de.md)** | [🇫🇷 Français](README.fr.md) | [🇪🇸 Español](README.es.md) | [🇯🇵 日本語](README.ja.md) | [🇵🇱 Polski](README.pl.md) | [🇹🇷 Türkçe](README.tr.md) | [🇨🇳 中文](README.zh.md) | [🇹🇼 繁體中文](README.zh-TW.md)

## ✨ Funktionen

- ⚡ **TL;DR & Decision Framework:** schneller 5-Schritte-Workflow plus klare Matrix, die Benutzeraufgaben Suchkanälen und GitHub-Qualifiern zuordnet.
- 🎯 **Projektkontext & Edge Cases:** prüft zuerst Manifeste; behandelt benannte Repos (vetting-only), projektsensible Inhalte und schwere Abhängigkeiten.
- 🔍 **Kuratierte Awesome-Listen & dynamische Suche:** Direktlinks zu 10 Schlüsselkatalogen + `awesome-<domain>`-Suche.
- 🧪 **Code-Prüfung:** untersucht Manifeste, Tests/CI, Bus-Faktor, Lock-in und versteckte Fallen (Telemetrie, `postinstall`-Skripte).
- 🛑 **Standardisiertes Output & HARD STOP:** gibt eine deterministische Vergleichstabelle aus (**MVP pick**, **Fallback**, **Defer** + optionale Runner-ups „Also worth considering") und blockiert Installationen, Prüfungen und `--dry-run`-Probes ohne ausdrückliche Freigabe.
- 📋 **Single-Repo-Verdikt:** dedizierte Vorlage (License / Activity / Bus factor / CI / Risks / Production-safe?) für „Ist dieses Repo sicher?“-Anfragen.
- 🚀 **Dringlichere Trigger:** die Beschreibung enthält explizite Trigger-Phrasen, um Undertriggering zu reduzieren.

## 📖 So verwenden Sie

Installieren Sie das Skill und bitten Sie dann den Agenten, Open-Source-Lösungen zu finden oder zu vergleichen:

```
„Finde das beste OSS für verteilte Task-Queues in Python"
„Ist dieses GitHub-Repo produktionssicher? <URL>"
„Vergleiche Celery vs. RQ vs. Dramatiq — MVP pick / Fallback / Defer"
„Welche Self-Hosted-Alternative zu unserem SaaS-Dashboard soll ich verwenden?"
```

Der Agent:
1. Prüft die Manifeste Ihres Projekts, um Konflikte zu vermeiden.
2. Durchsucht kuratierte Awesome-Listen + GitHub.
3. Prüfung: Bus-Faktor, CI, Telemetrie, `postinstall`-Fallen.
4. Gibt eine standardisierte Vergleichstabelle aus.
5. **STOP** – keine Installation ohne Ihre ausdrückliche Freigabe.

## 🔍 Suchstrategie

Das Skill nutzt einen zweistufigen Ansatz:

**Stufe 1: Kuratierte Kataloge (10 Awesome-Listen)**
- [Awesome Meta-Index](https://github.com/sindresorhus/awesome) – bereichsspezifische Listen entdecken
- [MCP-Server](https://github.com/punkpeye/awesome-mcp-servers)
- [Öffentliche APIs](https://github.com/public-apis/public-apis)
- [Build-your-own-x](https://github.com/codecrafters-io/build-your-own-x)
- [Python](https://github.com/vinta/awesome-python)
- [Node.js / TS](https://github.com/sindresorhus/awesome-nodejs)
- [Go](https://github.com/avelino/awesome-go)
- [CLI-Tools](https://github.com/agarrharr/awesome-cli-apps)
- [Self-Hosted / Docker](https://github.com/awesome-selfhosted/awesome-selfhosted)
- [Sicherheit](https://github.com/sbilly/awesome-security)

**Stufe 2: Gezielte GitHub-Suche**
- Bibliotheken: `<task> language:<lang> stars:>100`
- MCP-Server: `<tool> topic:mcp-server`
- Architektur-Referenzen: `<domain> stars:>200`
- Nischenbereiche: `awesome-<domain>` — ein **Repo-Namen-Muster auf GitHub** (keine CLI-Befehle), z. B. `awesome-mcp-server` → https://github.com/search?q=awesome-mcp-server&type=repositories. Oder `topic:awesome <domain>`

## 🛡️ Prüfkriterien

Der Agent **lehnt** Kandidaten ab, wenn:
- ❌ Archiviert / nicht mehr gewartet
- ❌ Kein CI, keine Tests oder fehlgeschlagener CI
- ❌ Bus-Faktor = 1 (ein einzelner inaktiver Autor)
- ❌ Pflichtmäßige Cloud-Telemetrie oder Authentifizierung
- ❌ Verdächtige `postinstall` / Build-Skripte
- ❌ Lizenzkonflikte (z. B. GPL in MIT-Projekt)
- ❌ Schwere Abhängigkeiten, die nicht auf Ihre Hardware passen

Der Agent **untersucht**:
- ✅ `LICENSE`, `README.md`, `package.json` / `pyproject.toml` / `Cargo.toml`
- ✅ `.github/workflows` (CI-Status, Testabdeckung)
- ✅ `CODEOWNERS` (Bus-Faktor)
- ✅ Letzte 30 Tage Commits (Aktivität)
- ✅ Offene Issues (kritische Bugs, Feature-Anfragen)

**Aktivitätsgrenzen (90 Tage):** <30 Tage = aktiv · 30–90 Tage = verdächtig (vor Auswahl prüfen) · 6+ Monate = **Defer** (nicht Ablehnung)

## 📊 Ausgabeformat

Der Agent gibt eine standardisierte Vergleichstabelle aus:

| # | Kandidat | Lizenz | Stack | Aktivität / CI | Risiken / Datenschutz | Urteil |
|---|---|---|---|---|---|---|
| 1 | [owner/repo](https://github.com/owner/repo) | MIT | Python 3.11+ | Letzter Commit: vor 2 Tagen, CI grün | Nur lokal, keine Telemetrie | **MVP pick** |
| 2 | [owner/repo](https://github.com/owner/repo) | Apache-2.0 | Node 18+ | Letzter Commit: vor 1 Woche, 3 offene kritische Issues | Cloud-Telemetrie | Fallback |
| 3 | [owner/repo](https://github.com/owner/repo) | GPL | Go 1.21 | Letzter Commit: vor 6 Monaten, inaktiv | Lizenzkonflikt | **Defer** |
| — | [owner/repo](https://github.com/owner/repo) | [Lizenz] | [Stack] | [Aktivität] | [Risiken] | Also worth considering |

**Empfehlung:** „Installiere #1, wenn [Bedingung], sonst #2, wenn [Bedingung]"

Für „Ist dieses eine Repo sicher?“-Anfragen verwendet der Agent eine **Single-Repo-Verdikt** -Vorlage:

| Signal | Befund |
|---|---|
| License | [SPDX + 1-Zeilen-Hinweis] |
| Activity | [letzter Commit, Release-Rhythmus] |
| Bus factor | [n Contributors in den letzten 90 T.] |
| CI / Tests | [Workflows, Abdeckung] |
| Kernrisiken | [Telemetrie, postinstall, Lock-in] |
| Production-safe? | **Ja / Nein / Defer** + 1-Zeilen-Grund |

**HARD STOP:** Keine Installation, keine Prüfung und keine `--dry-run`-Probes ohne ausdrückliche Freigabe.

> **Hinweis:** Wenn Ihr Agent-Client im Auto-Approve-Modus läuft, ist der HARD STOP nur empfehlend — die Durchsetzung liegt in der Tool-Freigabe-Ebene des Clients (ask/deny).

## ❓ FAQ

**F: Was tun, wenn kein OSS meinen Anforderungen entspricht?**
A: Der Agent erklärt, warum Kandidaten abgelehnt wurden, und schlägt entweder eine minimale eigene Implementierung oder eine geprüfte Non-OSS/API-Alternative vor.

**F: Kann ich den Vergleich überspringen und direkt den besten Kandidaten installieren?**
A: Nein. Der Agent erzwingt HARD STOP – jedes Befehl wird vor Ausführung ausdrücklich freigegeben.

**F: Funktioniert das Skill offline?**
A: Nein. Es benötigt Netzwerkkontakt zu GitHub und den kuratierten Katalogen.

**F: Kann ich den Awesome-Listen-Katalog anpassen?**
A: Ja. Bearbeiten Sie `skills/find-github-oss/SKILL.md`, um Katalog-URLs oder Suchqualifiern hinzuzufügen oder zu entfernen.

## 🚀 Installation

Lokal im Projekt (empfohlen):

```bash
npx skills add retvil/find-github-oss --skill find-github-oss
```

## 🤝 Mitwirkung

- Melde Bugs / Feature-Anfragen über [GitHub Issues](https://github.com/retvil/find-github-oss/issues)
- Trage Übersetzungen zu `docs/README.<lang>.md` und `docs/CHANGELOG.<lang>.md` bei
- Vorschläge für neue Awesome-Listen-Kataloge oder Prüfkriterien

## 💖 Autor & Support

**Alex "Nod33Eset" Myasoedov** · [GitHub](https://github.com/retvil) · [sdinc.dev](https://sdinc.dev)

**Crypto:**

- ₿ BTC: `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON: `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20): `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20): `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL): `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 Lizenz

MIT
