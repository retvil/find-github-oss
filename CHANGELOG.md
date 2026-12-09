# 📋 Changelog

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE) [![Skill](https://img.shields.io/badge/skill-find--github--oss-blue)](skills/find-github-oss/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](README.md)

**[🇬🇧 English](CHANGELOG.md)** | [🇷🇺 Русский](docs/CHANGELOG.ru.md) | [🇺🇦 Українська](docs/CHANGELOG.uk.md) | [🇰🇿 Қазақша](docs/CHANGELOG.kk.md) | [🇩🇪 Deutsch](docs/CHANGELOG.de.md) | [🇫🇷 Français](docs/CHANGELOG.fr.md) | [🇪🇸 Español](docs/CHANGELOG.es.md) | [🇯🇵 日本語](docs/CHANGELOG.ja.md) | [🇵🇱 Polski](docs/CHANGELOG.pl.md) | [🇹🇷 Türkçe](docs/CHANGELOG.tr.md) | [🇨🇳 中文](docs/CHANGELOG.zh.md) | [🇹🇼 繁體中文](docs/CHANGELOG.zh-TW.md)

## 🚀 [0.4.0] - 2026-12-09

### ✨ Added & Improved

- 📋 **Single-repo verdict template** — dedicated License / Activity / Bus factor / CI / Risks / Production-safe? shape for "is this repo safe?" requests (no more improvising a 3-candidate table for one repo).
- 🚀 **Pushy triggering** — description now carries explicit trigger phrases ("is this repo safe for prod?", "compare 3 OSS options for X", "best self-hosted alternative to a SaaS tool") to reduce undertriggering.
- 🧩 **Runner-ups** — output template allows 1–2 extra rows marked "Also worth considering" (not forced Defer) when the user wants a broader view than 3 candidates.
- 📖 **WHY not caps** — 4–5 rigid caps/MUST spots rephrased as reasoning; HARD STOP kept as the one safety gate that benefits from emphasis.

## 🚀 [0.3.0] - 2026-12-09

### ✨ Added & Improved

- 🎯 **SKILL ↔ docs consistency:** unified the "6+ months inactive = Defer (not reject)" verdict across SKILL.md and all 12 READMEs, with a 90-day activity window.
- 🔍 **Niche search clarified:** `awesome-<domain>` explained as a GitHub repo-name pattern with a concrete search example.
- 🛡️ **Auto-approve caveat:** HARD STOP now states it is advisory-only in auto-approve clients; enforcement belongs to the client's tool-permission layer.

## 🚀 [0.2.0] - 2026-12-09

### ✨ Added & Improved

- ⚡ Added `TL;DR` quick reference and `Decision Framework` (Search Channel vs GitHub Qualifiers).
- 🛡️ Upgraded Step 5 to `HARD STOP` with explicit confirmation protocol (blocks verification runs & `--dry-run` probes).
- 🧩 Added Edge Cases (named repo vetting-only, privacy-sensitive, heavy deps) and standardized comparison table.

## [0.1.5] - 2026-12-09

### ✨ Added & Improved

- 🌍 Full 12-language README and CHANGELOG translations.
- 📚 Expanded curated awesome-list catalog + dynamic `awesome-<domain>` search (v0.1.4).
- 🧩 Project manifest check, bus-factor & lock-in assessment (v0.1.3).

## [0.1.4] - 2026-12-09
- 📚 Expanded awesome-list catalog + dynamic `awesome-<domain>` search.

## [0.1.3] - 2026-12-09
- 🧩 Project manifest check, bus-factor & lock-in assessment, example table row.

## [0.1.2] - 2026-12-09
- 🔗 Direct catalog URLs, tests/CI & `postinstall` checks, comparison table.

## [0.1.1] - 2026-12-09
- 🎯 `When to Use This Skill`, search qualifiers, `When Nothing Fits`.

## [0.1.0] - 2026-12-09
- 🎉 Initial release of `find-github-oss`.
