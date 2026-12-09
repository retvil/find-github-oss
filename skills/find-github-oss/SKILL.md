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

### 1. Define Constraints
Before searching, identify:
- Language/stack and target OS (Linux / Windows / macOS)
- Acceptable licenses (`MIT`, `Apache-2.0`, `BSD` vs copyleft `GPL`/`AGPL`)
- Execution model: local-only vs cloud/external API calls
- Hardware or runtime limits (VRAM, CPU, no Docker, etc.)

### 2. Targeted Search
- Check relevant curated catalogs first if applicable (`awesome-mcp-servers`, `public-apis`, `build-your-own-x`).
- Run focused GitHub searches by keywords and qualifiers:
  - Libraries/CLI: `<task> language:<lang>`
  - MCP servers: `<tool> topic:mcp-server`
  - References: `<architecture/domain> stars:>200`

### 3. Strict Filtering (Do Not Trust Star Counts Blindly)
Reject noise and inspect real code:
- **Skip** archived repositories, unmaintained projects, and empty wrappers.
- **Check activity:** recent meaningful commits/releases and unresolved critical issues.
- **Inspect manifests and code:** read `pyproject.toml`, `package.json`, `Cargo.toml`, `Dockerfile`, and `LICENSE` — not just `README.md`.
- **Check hidden traps:** OS-incompatible extras, mandatory cloud telemetry, or heavy transitive dependencies.

### 4. Compare Up to 3 Candidates
Present a concise comparison with:
- Repository link, license, stack, and maintenance status
- Pros, cons, and integration effort
- Privacy / external data implications
- Explicit verdict: **MVP pick**, **Fallback**, and **What to defer**

### 5. STOP Before Modifying Anything
Do **not** run `pip install`, `npm install`, `npx skills add`, or edit project files without explicit user confirmation.

## When Nothing Fits
If no maintained, license-compatible OSS meets the constraints:
1. State plainly why candidates were rejected.
2. Propose either a minimal custom implementation or a vetted non-OSS/API alternative.
3. Ask the user how to proceed.
