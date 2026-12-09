# 🔎 find-github-oss

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-find--github--oss-blue)](../skills/find-github-oss/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**Skill para agentes de IA: buscar, verificar en el código y comparar repositorios open-source de GitHub (librerías, herramientas CLI, servidores MCP y referencias de arquitectura) sin confiar ciegamente en las estrellas.**

[🇬🇧 English](../README.md) | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.uk.md) | [🇰🇿 Қазақша](README.kk.md) | [🇩🇪 Deutsch](README.de.md) | [🇫🇷 Français](README.fr.md) | **[🇪🇸 Español](README.es.md)** | [🇯🇵 日本語](README.ja.md) | [🇵🇱 Polski](README.pl.md) | [🇹🇷 Türkçe](README.tr.md) | [🇨🇳 中文](README.zh.md) | [🇹🇼 繁體中文](README.zh-TW.md)

## ✨ Qué hace

- ⚡ **TL;DR y Decision Framework:** flujo rápido de 5 pasos + matriz clara que asigna tareas del usuario a canales de búsqueda y calificadores de GitHub.
- 🎯 **Contexto del proyecto y Edge Cases:** primero revisa los manifiestos; maneja repos nombrados (solo verificación), proyectos sensibles a la privacidad y dependencias pesadas.
- 🔍 **Listas awesome curadas y búsqueda dinámica:** enlaces directos a 10 catálogos clave + búsqueda `awesome-<domain>`.
- 🧪 **Verificación a nivel de código:** inspecciona manifiestos, pruebas/CI, bus factor, bloqueo y trampas ocultas (telemetría, scripts `postinstall`).
- 🛑 **Salida estandarizada y HARD STOP:** emite una tabla de comparación determinista (**MVP pick**, **Fallback**, **Defer** + runner-ups opcionales « Also worth considering ») y bloquea instalaciones, ejecuciones de verificación y sondas `--dry-run` sin aprobación explícita.
- 📋 **Veredicto para un solo repo:** plantilla dedicada (License / Activity / Bus factor / CI / Risks / Production-safe?) para las peticiones «¿es seguro este repo?».
- 🚀 **Disparadores más explícitos:** la descripción incluye frases de disparador explícitas para reducir el subdisparado.

## 📖 Cómo usarlo

Instala el skill y luego pide a tu agente que busque o compare soluciones open-source:

```
"Encuentra el mejor OSS para colas de tareas distribuidas en Python"
"¿Este repo de GitHub es seguro para producción? <URL>"
"Compara Celery vs RQ vs Dramatiq — MVP pick / Fallback / Defer"
"¿Qué alternativa autoalojada a nuestro dashboard SaaS debería usar?"
```

El agente:
1. Revisa los manifiestos de tu proyecto para evitar conflictos.
2. Busca en listas awesome curadas + GitHub.
3. Verificación: bus factor, CI, telemetría, trampas `postinstall`.
4. Emite una tabla de comparación estandarizada.
5. **STOP** — no instala sin tu aprobación explícita.

## 🔍 Estrategia de búsqueda

El skill usa un enfoque de dos niveles:

**Nivel 1: Catálogos curados (10 listas awesome)**
- [Awesome meta-índice](https://github.com/sindresorhus/awesome) — descubre listas por dominio
- [Servidores MCP](https://github.com/punkpeye/awesome-mcp-servers)
- [APIs públicas](https://github.com/public-apis/public-apis)
- [Build-your-own-x](https://github.com/codecrafters-io/build-your-own-x)
- [Python](https://github.com/vinta/awesome-python)
- [Node.js / TS](https://github.com/sindresorhus/awesome-nodejs)
- [Go](https://github.com/avelino/awesome-go)
- [Herramientas CLI](https://github.com/agarrharr/awesome-cli-apps)
- [Autoalojado / Docker](https://github.com/awesome-selfhosted/awesome-selfhosted)
- [Seguridad](https://github.com/sbilly/awesome-security)

**Nivel 2: Búsqueda dirigida en GitHub**
- Librerías: `<task> language:<lang> stars:>100`
- Servidores MCP: `<tool> topic:mcp-server`
- Referencias de arquitectura: `<domain> stars:>200`
- Dominios de nicho: `awesome-<domain>` — un **patrón de nombre de repositorio de GitHub** (no un comando CLI), p. ej. `awesome-mcp-server` → https://github.com/search?q=awesome-mcp-server&type=repositories. O `topic:awesome <domain>`

## 🛡️ Criterios de verificación

El agente **rechaza** candidatos con:
- ❌ Repos archivados / sin mantenimiento
- ❌ Sin CI, sin pruebas o CI fallido
- ❌ Bus factor = 1 (único autor inactivo)
- ❌ Telemetría de nube o autenticación obligatorias
- ❌ Scripts `postinstall` / de compilación sospechosos
- ❌ Conflictos de licencia (p. ej., GPL en un proyecto MIT)
- ❌ Dependencias pesadas que no encajan en tu hardware

El agente **inspecciona**:
- ✅ `LICENSE`, `README.md`, `package.json` / `pyproject.toml` / `Cargo.toml`
- ✅ `.github/workflows` (estado del CI, cobertura de pruebas)
- ✅ `CODEOWNERS` (bus factor)
- ✅ Commits de los últimos 30 días (actividad)
- ✅ Issues abiertos (bugs críticos, solicitudes de funciones)

**Ventana de actividad (90 días):** <30 días = activo · 30–90 días = dudoso (verificar antes de elegir) · 6+ meses = **Defer** (no rechazo)

## 📊 Formato de salida

El agente emite una tabla de comparación estandarizada:

| # | Candidato | Licencia | Stack | Actividad / CI | Riesgos / Privacidad | Veredicto |
|---|---|---|---|---|---|---|
| 1 | [owner/repo](https://github.com/owner/repo) | MIT | Python 3.11+ | Último commit: hace 2 d, CI verde | Solo local, sin telemetría | **MVP pick** |
| 2 | [owner/repo](https://github.com/owner/repo) | Apache-2.0 | Node 18+ | Último commit: hace 1 sem, 3 issues críticos abiertos | Telemetría de nube | Fallback |
| 3 | [owner/repo](https://github.com/owner/repo) | GPL | Go 1.21 | Último commit: hace 6 meses, inactivo | Conflicto de licencia | **Defer** |
| — | [owner/repo](https://github.com/owner/repo) | [licencia] | [stack] | [actividad] | [riesgos] | Also worth considering |

**Recomendación:** «Instala #1 si [condición], si no #2 si [condición]»

Para las peticiones «¿es seguro este repo?», el agente usa una plantilla de **veredicto para un solo repo**:

| Señal | Hallazgo |
|---|---|
| License | [SPDX + nota de una línea] |
| Activity | [último commit, cadencia de releases] |
| Bus factor | [n contribuidores en 90 d.] |
| CI / tests | [workflows, cobertura] |
| Riesgos clave | [telemetría, postinstall, lock-in] |
| Production-safe? | **Sí / No / Defer** + razón de una línea |

**HARD STOP:** No se permite ninguna instalación, ejecución de verificación ni sonda `--dry-run` sin aprobación explícita del usuario.

> **Nota:** si su cliente de agente funciona en modo de autoaprobación, el HARD STOP es solo orientativo — la ejecución corresponde a la capa de permisos de herramientas del cliente (ask/deny).

## ❓ FAQ

**P: ¿Qué pasa si ningún OSS cumple mis requisitos?**
R: El agente explicará por qué se rechazaron los candidatos y propondrá ya sea una implementación mínima propia o una alternativa no-OSS/API verificada.

**P: ¿Puedo saltarme la comparación e instalar directamente al mejor candidato?**
R: No. El agente impone el HARD STOP — cada comando debe aprobarse explícitamente antes de ejecutarse.

**P: ¿Funciona el skill sin conexión?**
R: No. Requiere acceso a la red a GitHub y a los catálogos curados.

**P: ¿Puedo personalizar el catálogo de listas awesome?**
R: Sí. Edita `skills/find-github-oss/SKILL.md` para añadir/quitar URLs de catálogos o calificadores de búsqueda.

## 🚀 Instalación

Local en tu proyecto (recomendado):

```bash
npx skills add retvil/find-github-oss --skill find-github-oss
```

## 🤝 Contribución

- Reporta bugs / solicitudes de funciones vía [GitHub Issues](https://github.com/retvil/find-github-oss/issues)
- Aporta traducciones a `docs/README.<lang>.md` y `docs/CHANGELOG.<lang>.md`
- Sugerencia de nuevos catálogos de listas awesome o criterios de verificación

## 💖 Autor y soporte

**Alex "Nod33Eset" Myasoedov** · [GitHub](https://github.com/retvil) · [sdinc.dev](https://sdinc.dev)

**Crypto:**

- ₿ BTC: `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON: `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20): `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20): `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL): `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 Licencia

MIT
