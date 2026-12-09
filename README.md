# 🔎 find-github-oss

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE) [![Skill](https://img.shields.io/badge/skill-find--github--oss-blue)](skills/find-github-oss/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](README.md)

**Agent skill for searching, vetting, and comparing open-source GitHub repositories (libraries, CLI tools, MCP servers, and architecture references) without blindly trusting star counts.**

**[🇬🇧 English](README.md)** | [🇷🇺 Русский](docs/README.ru.md) | [🇺🇦 Українська](docs/README.uk.md) | [🇰🇿 Қазақша](docs/README.kk.md) | [🇩🇪 Deutsch](docs/README.de.md) | [🇫🇷 Français](docs/README.fr.md) | [🇪🇸 Español](docs/README.es.md) | [🇯🇵 日本語](docs/README.ja.md) | [🇵🇱 Polski](docs/README.pl.md) | [🇹🇷 Türkçe](docs/README.tr.md) | [🇨🇳 中文](docs/README.zh.md) | [🇹🇼 繁體中文](docs/README.zh-TW.md)

## ✨ What it does

- ⚡ **TL;DR & Decision Framework:** fast 5-step workflow plus a clear matrix mapping user tasks to search channels and GitHub qualifiers.
- 🎯 **Project context & Edge Cases:** checks manifests first; handles named repos (vetting-only, single-repo verdict template), privacy-sensitive projects, and heavy dependencies.
- 🔍 **Curated awesome-lists & dynamic search:** direct links to 10 key catalogs + `awesome-<domain>` search.
- 🧪 **Code-level vetting:** inspects manifests, tests/CI, bus factor, lock-in, and hidden traps (telemetry, `postinstall` scripts).
- 🛑 **Standardized Output & HARD STOP:** outputs a deterministic comparison table (**MVP pick**, **Fallback**, **Defer**, + optional "Also worth considering" runner-ups) and blocks installs, verification runs, and `--dry-run` probes without explicit approval.
- 📋 **Single-repo verdict:** a dedicated template (License / Activity / Bus factor / CI / Risks / Production-safe?) for "is this repo safe?" requests.
- 🚀 **Pushy triggering:** the description includes explicit trigger phrases ("is this repo safe for prod?", "compare 3 OSS options", "best self-hosted alternative to a SaaS tool") to avoid undertriggering.

## 📖 How to Use

Install the skill, then ask your agent to find or compare open-source solutions:

```
"Find the best OSS for distributed task queues in Python"
"Is this GitHub repo safe for production? <URL>"
"Compare Celery vs RQ vs Dramatiq — MVP pick / Fallback / Defer"
"Which self-hosted alternative to our SaaS dashboard should I use?"
```

The agent will:
1. Check your project manifests to avoid conflicts.
2. Search curated awesome-lists + GitHub.
3. Vetting: bus factor, CI, telemetry, `postinstall` traps.
4. Output a standardized comparison table (or a single-repo verdict if you named one repo).
5. **STOP** — no install without your explicit approval.

## 🔍 Search Strategy

The skill uses a two-tier approach:

**Tier 1: Curated Catalogs (10 awesome-lists)**
- [Awesome meta-index](https://github.com/sindresorhus/awesome) — discover domain-specific lists
- [MCP servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Public APIs](https://github.com/public-apis/public-apis)
- [Build-your-own-x](https://github.com/codecrafters-io/build-your-own-x)
- [Python](https://github.com/vinta/awesome-python)
- [Node.js / TS](https://github.com/sindresorhus/awesome-nodejs)
- [Go](https://github.com/avelino/awesome-go)
- [CLI tools](https://github.com/agarrharr/awesome-cli-apps)
- [Self-hosted / Docker](https://github.com/awesome-selfhosted/awesome-selfhosted)
- [Security](https://github.com/sbilly/awesome-security)

**Tier 2: Targeted GitHub Search**
- Libraries: `<task> language:<lang> stars:>100`
- MCP servers: `<tool> topic:mcp-server`
- Architecture references: `<domain> stars:>200`
- Niche domains: `awesome-<domain>` — a GitHub **repo-name pattern** (not a CLI command); e.g., `awesome-mcp-server` → https://github.com/search?q=awesome-mcp-server&type=repositories. Or `topic:awesome <domain>`

## 🛡️ Vetting Criteria

The agent **rejects** candidates with:
- ❌ Archived / unmaintained repos
- ❌ No CI, no tests, or failing CI
- ❌ Bus factor = 1 (single inactive author)
- ❌ Mandatory cloud telemetry or auth
- ❌ Suspicious `postinstall` / build scripts
- ❌ License conflicts (e.g., GPL in MIT project)
- ❌ Heavy dependencies that don't fit your hardware

The agent **inspects**:
- ✅ `LICENSE`, `README.md`, `package.json` / `pyproject.toml` / `Cargo.toml`
- ✅ `.github/workflows` (CI status, test coverage)
- ✅ `CODEOWNERS` (bus factor)
- ✅ Last 30 days of commits (activity)
- ✅ Open issues (critical bugs, feature requests)

**Activity window (90 days):** <30d = active · 30–90d = suspect (verify before picking) · 6+ months = **Defer** (not reject)

## 📊 Output Format

The agent outputs a standardized comparison table. For "compare N candidates" tasks, the table shows up to 3 primary rows (MVP / Fallback / Defer) plus 1–2 optional "Also worth considering" runner-ups when the user wants a broader view:

| # | Candidate | License | Stack | Activity / CI | Risks / Privacy | Verdict |
|---|---|---|---|---|---|---|
| 1 | [owner/repo](https://github.com/owner/repo) | MIT | Python 3.11+ | Last commit: 2d ago, CI passing | Local-only, no telemetry | **MVP pick** |
| 2 | [owner/repo](https://github.com/owner/repo) | Apache-2.0 | Node 18+ | Last commit: 1w ago, 3 open critical issues | Cloud telemetry | Fallback |
| 3 | [owner/repo](https://github.com/owner/repo) | GPL | Go 1.21 | Last commit: 6mo ago, inactive | License conflict | **Defer** |
| — | [owner/repo](https://github.com/owner/repo) | [license] | [stack] | [activity] | [risks] | Also worth considering |

**Recommendation:** "Install #1 if [condition], else #2 if [condition]"

For "is this one repo safe?" tasks, the agent uses a **single-repo verdict** template instead:

| Signal | Finding |
|---|---|
| License | [SPDX + 1-line note] |
| Activity | [last commit, release cadence] |
| Bus factor | [n contributors in last 90d] |
| CI / tests | [workflows, coverage] |
| Key risks | [telemetry, postinstall, lock-in] |
| Production-safe? | **Yes / No / Defer** + 1-line reason |

**HARD STOP:** No install, verification runs, or `--dry-run` probes without explicit user approval.

> **Note:** If your agent client runs in auto-approve mode, HARD STOP is advisory-only — enforcement belongs to the client's tool-permission layer (ask/deny).

## ❓ FAQ

**Q: What if no OSS fits my requirements?**
A: The agent will explain why candidates were rejected and propose either a minimal custom implementation or a vetted non-OSS/API alternative.

**Q: Can I skip the comparison and just install the top candidate?**
A: No. The agent enforces the HARD STOP — you must explicitly approve each command before it runs.

**Q: Does the skill work offline?**
A: No. It requires network access to GitHub and the curated catalogs.

**Q: Can I customize the awesome-list catalog?**
A: Yes. Edit `skills/find-github-oss/SKILL.md` to add/remove catalog URLs or search qualifiers.

## 🚀 Install

Local to your project (recommended):

```bash
npx skills add retvil/find-github-oss --skill find-github-oss
```

## 🤝 Contributing

- Report bugs / feature requests via [GitHub Issues](https://github.com/retvil/find-github-oss/issues)
- Contribute translations to `docs/README.<lang>.md` and `docs/CHANGELOG.<lang>.md`
- Suggest new awesome-list catalogs or vetting criteria

## 💖 Author & support

**Alex "Nod33Eset" Myasoedov** · [GitHub](https://github.com/retvil) · [sdinc.dev](https://sdinc.dev)

**Crypto:**

- ₿ BTC: `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON: `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20): `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20): `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL): `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 License

MIT
