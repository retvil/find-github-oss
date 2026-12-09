# 📋 Änderungsprotokoll

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-find--github--oss-blue)](../skills/find-github-oss/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

[🇬🇧 English](../CHANGELOG.md) | [🇷🇺 Русский](CHANGELOG.ru.md) | [🇺🇦 Українська](CHANGELOG.uk.md) | [🇰🇿 Қазақша](CHANGELOG.kk.md) | **[🇩🇪 Deutsch](CHANGELOG.de.md)** | [🇫🇷 Français](CHANGELOG.fr.md) | [🇪🇸 Español](CHANGELOG.es.md) | [🇯🇵 日本語](CHANGELOG.ja.md) | [🇵🇱 Polski](CHANGELOG.pl.md) | [🇹🇷 Türkçe](CHANGELOG.tr.md) | [🇨🇳 中文](CHANGELOG.zh.md) | [🇹🇼 繁體中文](CHANGELOG.zh-TW.md)

## 🚀 [0.4.0] - 2026-12-09

### ✨ Hinzugefügt & verbessert

- 📋 **Single-Repo-Verdikt-Vorlage** — dedizierte Struktur (License / Activity / Bus factor / CI / Risks / Production-safe?) für „Ist dieses Repo sicher?“-Anfragen; kein Improvisieren einer 3-Kandidaten-Tabelle für ein einzelnes Repo mehr.
- 🚀 **Dringlichere Trigger** — die Beschreibung enthält jetzt explizite Trigger-Phrasen („Ist dieses Repo prod-sicher?“, „Vergleiche 3 OSS-Optionen für X“, „Beste Self-Hosted-Alternative zu einem SaaS-Tool“), um Undertriggering zu reduzieren.
- 🧩 **Runner-ups** — das Ausgabe-Template erlaubt 1–2 zusätzliche Zeilen mit der Markierung „Also worth considering“ (kein erzwungener Defer), wenn der Nutzer einen breiteren Blick als 3 Kandidaten möchte.
- 📖 **WHY statt caps** — 4–5 starre caps/MUST-Stellen wurden als Begründung umformuliert; der HARD STOP bleibt das einzige Sicherheitstor, das von Hervorhebung tatsächlich profitiert.

## 🚀 [0.3.0] - 2026-12-09

### ✨ Hinzugefügt & verbessert

- 🎯 **SKILL ↔ docs Konsistenz:** Das Urteil „6+ Monate inaktiv = Defer (keine Ablehnung)“ wurde in SKILL.md und allen 12 READMEs vereinheitlicht, mit einem 90-Tage-Aktivitätsfenster.
- 🔍 **Nischensuche klargestellt:** `awesome-<domain>` wurde als GitHub-Repo-Namen-Muster mit einem konkreten Suchbeispiel erklärt.
- 🛡️ **Auto-Approve-Hinweis:** HARD STOP wird in Auto-Approve-Clients als empfehlenswert (advisory-only) deklariert; die Durchsetzung liegt in der Tool-Freigabe-Ebene des Clients.

## 🚀 [0.2.0] - 2026-12-09

### ✨ Hinzugefügt & verbessert

- ⚡ `TL;DR` und `Decision Framework` hinzugefügt.
- 🛡️ Schritt 5 zu `HARD STOP` ausgebaut (inkl. `--dry-run`-Verbot).
- 🧩 Edge Cases und standardisierte Tabelle ergänzt.

## [0.1.5] - 2026-12-09
- 🌍 Vollständige Übersetzungen von README und CHANGELOG in 12 Sprachen.
- 📚 Erweitertes Awesome-Listen-Katalog + dynamische `awesome-<domain>`-Suche (v0.1.4).
- 🧩 Projekt-Manifestprüfung, Bus-Faktor- & Lock-in-Bewertung (v0.1.3).

## [0.1.4] - 2026-12-09
- 📚 Erweitertes Awesome-Listen-Katalog + dynamische `awesome-<domain>`-Suche.

## [0.1.3] - 2026-12-09
- 🧩 Projekt-Manifestprüfung, Bus-Faktor- & Lock-in-Bewertung, Beispielzeile in der Tabelle.

## [0.1.2] - 2026-12-09
- 🔗 Direkte Katalog-URLs, Tests/CI- & `postinstall`-Prüfungen, Vergleichstabelle.

## [0.1.1] - 2026-12-09
- 🎯 `When to Use This Skill`, Suchqualifikatoren, `When Nothing Fits`.

## [0.1.0] - 2026-12-09
- 🎉 Erste Veröffentlichung von `find-github-oss`.
