---
name: find-github-oss
description: Search, verify, and compare open-source GitHub repositories, libraries, MCP servers, and CLI tools for a specific engineering task without blindly trusting star counts.
---

# Find GitHub OSS

Use this skill when you need to find a reliable open-source solution on GitHub (library, CLI tool, MCP server, or architecture reference) for a specific engineering task.

## Workflow
1. **Define constraints:** language/stack, target OS, acceptable licenses (MIT/Apache-2.0/BSD vs GPL), local vs cloud execution, and hardware limits (e.g. VRAM/CPU).
2. **Targeted search:**
   - First check relevant curated catalogs (`awesome-mcp-servers`, `public-apis`, `build-your-own-x`, `awesome-claude-plugins`) or `npx skills find <query>` if looking for agent tools.
   - Run focused GitHub searches by keywords and stack (e.g. `topic:mcp-server`, `language:python`).
3. **Strict filtering (reject noise):**
   - Ignore archived repositories, unmaintained projects, and empty wrappers.
   - Check recent meaningful commits/releases and open critical issues.
   - Inspect actual code and manifests (`pyproject.toml`, `package.json`, `Dockerfile`), not just `README.md`.
4. **Compare up to 3 candidates:**
   - Link, license, stack, pros/cons, integration effort, and external data/privacy implications.
   - Explicitly name: **MVP pick**, **fallback**, and **what to defer**.
5. **STOP:** do not install packages (`pip install`, `npm i`, `npx skills add`) or modify project files without explicit user confirmation.
