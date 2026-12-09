---
name: find-github-oss
description: Search, verify, and compare open-source GitHub repositories, libraries, MCP servers, and CLI tools for a specific engineering task without blindly trusting star counts.
---

# Find GitHub OSS

Use this skill to discover, vet, and compare open-source solutions on GitHub before adding dependencies or writing custom infrastructure.

## When to Use This Skill

Use this skill when the user:
- Asks to find a library, framework, CLI tool, or MCP server on GitHub for a task
- Wants to compare open-source alternatives ("what is the best OSS for X?")
- Needs architectural references from real open-source projects before building an MVP
- Asks whether a GitHub repository is maintained, safe, or suitable for production

Do **not** use this skill for finding agent skills (`npx skills find` / `find-skills` handles that).

## Workflow

### 1. Define Constraints & Check Project Context
Before searching:
- Check the current project's manifests (`pyproject.toml`, `package.json`, `Cargo.toml`) so you do not recommend a library that conflicts with existing versions or duplicates what is already installed.
- Identify language/stack, target OS (Linux / Windows / macOS), acceptable licenses (`MIT`, `Apache-2.0`, `BSD` vs `GPL`/`AGPL`), execution model (local-only vs cloud), and hardware limits (VRAM, CPU, no Docker).

### 2. Targeted Search
- Check relevant curated catalogs first if applicable:
  - Awesome meta-index: https://github.com/sindresorhus/awesome
  - MCP servers: https://github.com/punkpeye/awesome-mcp-servers
  - Public APIs: https://github.com/public-apis/public-apis
  - Architecture / build-from-scratch: https://github.com/codecrafters-io/build-your-own-x
  - Python: https://github.com/vinta/awesome-python
  - Node.js / TS: https://github.com/sindresorhus/awesome-nodejs
  - Go: https://github.com/avelino/awesome-go
  - CLI tools: https://github.com/agarrharr/awesome-cli-apps
  - Self-hosted / Docker: https://github.com/awesome-selfhosted/awesome-selfhosted
  - Security: https://github.com/sbilly/awesome-security
- If the task is in a niche domain not covered above, run 1 targeted awesome-list search (`awesome-<domain>` or `topic:awesome <domain>`) before searching individual repos.
- Run focused GitHub searches by keywords and qualifiers:
  - Libraries/CLI: `<task> language:<lang>`
  - MCP servers: `<tool> topic:mcp-server`
  - References: `<architecture/domain> stars:>200`

### 3. Strict Filtering (Do Not Trust Star Counts Blindly)
Reject noise and inspect real code:
- **Skip** archived repositories, unmaintained projects, and empty wrappers.
- **Check activity & bus factor:** recent meaningful commits/releases, open critical issues, presence of tests/CI, and whether maintenance depends on a single inactive author.
- **Inspect manifests and code:** read `pyproject.toml`, `package.json`, `Cargo.toml`, `Dockerfile`, and `LICENSE` — not just `README.md`.
- **Check hidden traps & lock-in:** OS-incompatible extras, mandatory cloud telemetry, heavy transitive dependencies, suspicious `postinstall`/build scripts, and how hard it is to replace later.

### 4. Compare Up to 3 Candidates
Present a concise table plus brief notes:

| Candidate | License | Stack | Activity / CI | Risks / Privacy | Verdict |
| --- | --- | --- | --- | --- | --- |
| [owner/repo](https://github.com/owner/repo) | MIT | Python 3.11+ | Active, CI passing | Local only, heavy torch dep | **MVP pick** |

Explicitly state **MVP pick**, **Fallback**, and **What to defer**.

### 5. STOP Before Modifying Anything
Do **not** run `pip install`, `npm install`, `npx skills add`, or edit project files without explicit user confirmation.

## When Nothing Fits
If no maintained, license-compatible OSS meets the constraints:
1. State plainly why candidates were rejected.
2. Propose either a minimal custom implementation or a vetted non-OSS/API alternative.
3. Ask the user how to proceed.
