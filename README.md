<div align="center">

<img src="assets/aevrix-header.svg" alt="AEVRIX — Bounded program execution for AI agents" width="100%">

<p>
  <a href="https://www.npmjs.com/package/aeverix-mcp"><img src="https://img.shields.io/npm/v/aeverix-mcp?style=flat-square&amp;label=npm&amp;color=526b7c" alt="npm package version"></a>
  <a href="https://verifymcp.io/servers/mmxb88-aeverix/aeverix-mcp"><img src="https://verifymcp.io/badge/mmxb88-aeverix/aeverix-mcp.svg" alt="Independent VerifyMCP trust score"></a>
  <img src="https://img.shields.io/badge/transport-stdio-526b7c?style=flat-square" alt="Local stdio transport">
  <img src="https://img.shields.io/badge/cloud-in%20development-526b7c?style=flat-square" alt="Cloud in development">
</p>

**A research-engineering project for bounded computation in agentic systems.**

[Overview](#overview) · [Architecture](#architecture) · [Tools](#mcp-tools) · [Quick start](#quick-start) · [Research direction](#research-direction) · [Trust](#trust-and-transparency)

</div>

## Overview

AI agents can benefit from a dedicated execution interface for small, explicit programs rather than relying on free-form reasoning for every computational task. **AEVRIX** explores that interface through the Model Context Protocol (MCP).

The published local server exposes three operations: static inspection, bounded execution and batch processing. It is designed around explicit inputs and constraints. Bounded execution does not by itself establish operating-system isolation, determinism across environments, or a security certification.

| Interface | Role |
| :--- | :--- |
| **Static inspection** | Examine a program and its permission requirements without executing it. |
| **Bounded execution** | Execute a supported program through a constrained runtime. |
| **Batch processing** | Submit multiple supported programs through a single tool call. |

## Architecture

<p align="center"><img src="assets/architecture.svg" alt="Published local MCP path and proposed remote cloud architecture; cloud is not released." width="100%"></p>

### Request routing

<p align="center"><img src="assets/tool-routing.gif" alt="Animated conceptual routing from an MCP request to one of three independent tools: check, run or batch, then a result." width="100%"></p>

<sub>Conceptual animation, not captured runtime telemetry. Each call selects one tool independently; static inspection is not depicted as a mandatory precondition for every execution.</sub>

## MCP tools

| Tool | Input intent | Expected role |
| :--- | :--- | :--- |
| `aevrix_check` | Source to inspect | Report static analysis or diagnostics. |
| `aevrix_run` | Source to execute | Return a bounded program result or an error. |
| `aevrix_batch` | Collection of programs | Return batch results and applicable errors. |

The authoritative tool schemas are those returned by `tools/list` on the installed release. Tool descriptions, argument coverage and executable examples are being improved in the private qualification track.

## Quick start

**Prerequisites:** a compatible local stdio MCP client and the Node.js version required by the selected npm package. Inspect the package, its license and release metadata before installation.

Example configuration for a client using the conventional `mcpServers` format, pinned to the publicly listed release:

```json
{
  "mcpServers": {
    "aevrix": {
      "command": "npx",
      "args": ["-y", "aeverix-mcp@0.0.29"]
    }
  }
}
```

1. Confirm the release is available and appropriate for your environment.
2. Add the configuration to your client's local MCP settings.
3. Inspect the advertised tools and schemas before calling them.

The configuration starts a local program; review its trust and execution permissions first. Client-specific setup varies. This is **not** a remote ChatGPT, Claude or Gemini catalog installation.

## Research direction

AEVRIX is being developed around four engineering questions:

| Area | Design objective |
| :--- | :--- |
| Execution semantics | Explicit behavior for supported source programs and diagnostics. |
| Resource governance | Enforce measurable computation, output and workload boundaries. |
| Agent interfaces | Improve schema clarity, discoverability and interoperability. |
| Verification | Bind release claims to reproducible tests, artifact integrity and independent evidence. |

The project distinguishes design objectives from demonstrated results. No peer-reviewed publication, formal proof, performance superiority or independent security certification is claimed here.

## Release and development status

| Track | Status |
| :--- | :--- |
| Local npm distribution | Publicly listed; see the registry and independent report. |
| Remote MCP / HTTPS | Private development; not publicly released. |
| OAuth and account separation | Private candidate modules; live identity-provider qualification pending. |
| Build provenance | Qualification and distribution strategy in development. |
| Official assistant catalogs | Target distribution channels; admission not claimed. |

Cloud availability, engine qualifications and catalog acceptance will be announced only after relevant gates have passed. The public repository is not a downloadable copy of the proprietary engine.

## Trust and transparency

- **Independent assessment:** [VerifyMCP — current published-package report](https://verifymcp.io/servers/mmxb88-aeverix/aeverix-mcp). The linked score is external and may change; it is not a security endorsement.
- **Security reporting:** [SECURITY.md](SECURITY.md).
- **Distribution identity:** [DIRECTORY-SUBMISSION.md](DIRECTORY-SUBMISSION.md).
- **Copyright and licensing:** [COPYRIGHT.md](COPYRIGHT.md).

The public package and future commercial components may have different licensing terms. Previously granted licenses remain applicable to the material covered by them. No license to private source code is granted by this documentation repository.

## Project information

| | |
| :--- | :--- |
| Project | AEVRIX |
| Publisher | [mmxb88](https://github.com/mmxb88) |
| MCP identity | `io.github.mmxb88/aeverix` |
| Public package | [aeverix-mcp](https://www.npmjs.com/package/aeverix-mcp) |
| Maintainer | Maher Daoud Brikci |

---

<div align="center">
<sub>AEVRIX · Research engineering for agent infrastructure<br>Copyright © 2026 Maher Daoud Brikci.</sub>
</div>
