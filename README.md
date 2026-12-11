<div align="center">

# AEVRIX

### AI reasons. AEVRIX computes.

**A programming language and resource-aware execution platform designed for AI agents.**

<img src="assets/language-platform.svg" width="100%" alt="AEVRIX connects AI intent to a dedicated language and execution engine under host resource policy.">

[Website](https://aevrix-vq0b.onrender.com) · [Documentation review · Revue documentaire](GETTING-STARTED.md) · [Professional](https://aevrix-billing.onrender.com/)

</div>

> [!WARNING]
> **Historical MCP packages: do not install or run.** Evaluation of historical `aeverix-mcp` artifacts, including releases `0.0.9` and `0.0.29` and the unpublished `0.0.30` candidate, is paused. This repository offers a documentation-only review. This notice does not claim that a compromise occurred or change any existing license.
>
> **Paquets MCP historiques : ne pas installer ni exécuter.** L’évaluation des artefacts historiques `aeverix-mcp`, notamment les versions `0.0.9`, `0.0.29` et le candidat non publié `0.0.30`, est suspendue. Le parcours proposé porte uniquement sur la documentation. Cet avis ne conclut pas à une compromission et ne change aucune licence existante.

## Diagnostic local gratuit / Free local diagnostic

**Version exacte : [aeverix-mcp-diagnostic@0.0.1-r144.2](https://www.npmjs.com/package/aeverix-mcp-diagnostic/v/0.0.1-r144.2)** · [Registre MCP officiel / Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.mmxb88%2Faeverix-mcp-diagnostic/versions/0.0.1-r144.2) · [Cinq testeurs volontaires / Five volunteer testers](https://github.com/mmxb88/AEVRIX-MCP-Diagnostic/issues/1).

Un seul outil MCP en lecture seule sur des données fictives, en local (stdio, Node 24 ou plus récent). Ne contient ni le moteur AEVRIX ni Professional, et aucun serveur distant n'est disponible. Suivez le [guide d'installation et de vérification](https://github.com/mmxb88/AEVRIX-MCP-Diagnostic#readme). Les anciens paquets `aeverix-mcp` restent hors périmètre.

One local read-only tool on fictional data (stdio, Node 24+). It does not include the AEVRIX engine, Professional or any hosted MCP endpoint. Pin the exact release; the unqualified `latest` is still a reservation placeholder.

## Pourquoi AEVRIX ?

AEVRIX est conçu pour donner aux agents IA un langage typé et un modèle d’exécution explicite. L’objectif est de pouvoir examiner un calcul, définir ses limites et transmettre un résultat structuré à une autre application. La revue disponible aujourd’hui se limite à la documentation et aux scénarios fictifs. [Commencer la revue documentaire](GETTING-STARTED.md#français--examiner-la-documentation-sans-exécuter-de-logiciel).

## Why AEVRIX exists

AI agents reason about intent, generate logic and orchestrate software. But an agent's reasoning is not itself a computational execution model. Exact arithmetic, enforceable constraints and structured results require explicit semantics.

AEVRIX is designed to give agents their own programming substrate: a language, compiler and runtime that turn generated programs into machine-readable outcomes under host-controlled execution policy.

It is not an AI model, a prompt framework or simply an MCP wrapper.

## The platform

| Pillar | Purpose |
| :--- | :--- |
| **AEVRIX Language** | Express computations through typed functions, checked arithmetic, conditions, assertions, bounded recursion and immutable integer lists. |
| **AEVRIX Engine** | Execute supported programs through reference interpretation or reusable bytecode; optionally select the execution path from program structure. |
| **Resource governance** | Bound logical work and output; apply cooperative deadlines and explicit host-controlled permissions. |
| **AEVRIX MCP** | Make static inspection, execution and batch computation accessible to compatible AI clients. |
| **Capacity Advisor** | Evaluate workload constraints against measured throughput, latency and resource usage. |

## Technology

**Explicit semantics.** Exact signed 64-bit arithmetic and typed outcomes make computational values usable by other software without relying on an agent's narrative interpretation.

**Execution architecture.** A reference interpreter and bytecode machine provide distinct execution paths. Static analysis, diagnostics and separate compilation targets support a language-centered approach.

**Control by design.** Execution limits and permissions belong to the host. A program cannot elevate its own output permissions. Logical budgets are not a complete operating-system sandbox.

**Portability.** Separate engineering distributions contain WebAssembly and C99 compilation for a supported subset of the language, outside the published MCP package.

## Applications

| Domain | What AEVRIX is designed to support |
| :--- | :--- |
| Agent decision systems | Explicit numeric constraints, rules and assertions. |
| Software automation | Structured computation and bounded batches of independent programs. |
| Developer infrastructure | Language-level inspection, resource-aware runtime integration and machine-readable results. |
| Infrastructure planning | Capacity assessment based on measured workloads and defined constraints. |

## Research direction

The platform is expanding beyond individual program execution into dependency-aware workflows, typed data exchange between computational stages, structured-data processing and adaptive resource governance.

These are private engineering tracks, distinct from the distributed MCP Core. They describe research directions rather than available public features, performance guarantees or disclosure of proprietary implementation details.

## AEVRIX Professional

**Capacity Advisor — evidence-based infrastructure decisions.**

Evaluate workload requirements against observed throughput, latency and resource use. Intended for teams that need to reason about capacity constraints using measured data.

[Explore AEVRIX Professional](https://aevrix-billing.onrender.com/) · Listed plan: US$19/month. Consult the storefront for current availability and subscription terms.

## Ecosystem

- [Documentation review](GETTING-STARTED.md) — architecture, boundaries and an example to review without software.
- [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.mmxb88%2Faeverix/versions/0.0.29) — historical server identity; not a usage recommendation.
- [Independent assessment](https://verifymcp.io/servers/mmxb88-aeverix/aeverix-mcp) — external package report.
- [Security](SECURITY.md) · [Licensing](COPYRIGHT.md).

The historical public MCP package was designed for local stdio; use is paused. Cloud connectivity and official assistant catalog admission are separate development tracks. The public documentation repository does not distribute proprietary source; previously granted package licenses remain applicable.

---

<div align="center">

**AEVRIX** · Programming infrastructure for the agentic era.

Copyright © 2026 Maher Daoud Brikci.

</div>

## Independent directory references

- [VerifyMCP automated assessment](https://verifymcp.io/servers/mmxb88-aeverix/aeverix-mcp).
- [getmcpindex registry catalog](https://getmcpindex.com/catalog/81/) — registry identifier `io.github.mmxb88/aeverix`.
- [Mare Liberum registry index](https://mareliberum.dev/index/2312).

These entries identify the public local MCP distribution; they do not establish endorsement, certification or availability of the proprietary engine.

## Related products by the same author

Independent products by Maher Daoud-Brikci. Each product has its own availability, licensing and qualification boundaries; no integration or shared production assurance is implied.

- [QryptPath](https://mmxb88.github.io/QryptPath/) — Cryptographic inventory review and post-quantum migration planning; local evaluation pilot.
- [CTXVYR](https://ctxvyr-engine.maherdaoudbricki.workers.dev/) — Local-first project context, evidence tracking and context optimization for AI agents; experimental local MCP package.
- [Bastion Agent Defense](https://mmxb88.github.io/Bastion-Agent-Defense/) — Experimental defensive endpoint observation and controls against automated abuse; alpha preview.
- [AxiomFlux](https://axiomflux-demo.cladgiant2.chatgpt.site/en/) — Experimental swap-quote simulation; no wallet required for the public demo.
