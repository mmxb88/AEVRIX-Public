<div align="center">

# AEVRIX

### Intelligence needs an execution layer.

**Bounded computation. Explicit permissions. Typed results.**

[Get started](#get-started) · [Architecture](#architecture) · [Professional](#professional) · [Security](SECURITY.md)

[Website](https://aevrix-vq0b.onrender.com) · [npm](https://www.npmjs.com/package/aeverix-mcp/v/0.0.29) · [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.mmxb88%2Faeverix/versions/0.0.29) · [VerifyMCP](https://verifymcp.io/servers/mmxb88-aeverix/aeverix-mcp)

<img src="assets/execution-layer.svg" width="100%" alt="AEVRIX execution layer: agent request, bounded runtime with host permissions, typed result">

</div>

## The product

AEVRIX is an execution runtime for AI agents. Through the Model Context Protocol, an agent can delegate explicit computations to a dedicated language runtime, inspect permissions before execution and obtain machine-readable results.

Rather than leaving computational work entirely to model inference, AEVRIX provides a defined interface for supported programs, checked arithmetic, bounded workloads and structured outputs.

| **Inspect** | **Execute** | **Orchestrate** |
| :--- | :--- | :--- |
| `aevrix_check` | `aevrix_run` | `aevrix_batch` |
| Inspect source and required permissions without running the program. | Execute a supported program within logical limits. | Submit multiple programs and consume ordered, per-item results. |

## Architecture

| Layer | Capability |
| :--- | :--- |
| Agent interface | Local MCP stdio; JSON-RPC tool discovery and invocation. |
| Execution policy | Host-controlled output permission; logical instruction budgets and cooperative deadlines. |
| Runtime | Reference interpreter, bytecode VM and optional syntax-based engine selection. |
| Results | Text or typed structured output, including exact int64 decimal strings, lists and booleans. |

Logical execution limits are not a complete operating-system sandbox. The public package is local; Cloud MCP and official assistant catalog access are separate development tracks.

## Get started

**MCP Core 0.0.29** · MIT distribution · Local stdio

Install in your project with a supported Node.js LTS release:

```sh
npm install --ignore-scripts --save-exact aeverix-mcp@0.0.29
```

Connect a compatible local MCP client. For clients using the conventional configuration:

```json
{
  "mcpServers": {
    "aevrix": {
      "command": "node",
      "args": ["/absolute/path/node_modules/aeverix-mcp/launcher.cjs"]
    }
  }
}
```

Replace the path with your actual installation location. For VS Code, use the `servers` configuration with `type: "stdio"`. Inspect the package and its advertised tool schemas before use.

### Execute an explicit program

Invoke `aevrix_run` with:

```json
{"code":"emit 6 * 7;","engine":"auto","format":"structured"}
```

The expected typed value is int64 `42`. The trusted host must explicitly enable `--allow-emit` on the launcher for output; an agent cannot grant itself this permission. Static checking remains available without the grant.

The published package contains Linux x64, Windows x64 and macOS ARM64 binaries; native runtime evidence is documented for Linux x64, with the other targets cross-built. Pin the package version rather than assuming the npm default tag.

## Professional

**Capacity Advisor** is the separate commercial product track for infrastructure decisions. It evaluates measured throughput, latency and resource usage against configurable workload constraints.

[Explore AEVRIX Professional](https://aevrix-billing.onrender.com/) · Listed plan: US$19/month. See the storefront for current availability, eligibility, subscription terms and final price before purchase.

## Distribution and trust

| Resource | Access |
| :--- | :--- |
| Public MCP core | [npm package](https://www.npmjs.com/package/aeverix-mcp/v/0.0.29) |
| MCP identity | [io.github.mmxb88/aeverix](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.mmxb88%2Faeverix/versions/0.0.29) |
| Independent assessment | [VerifyMCP](https://verifymcp.io/servers/mmxb88-aeverix/aeverix-mcp) |
| Security reporting | [SECURITY.md](SECURITY.md) |
| Attribution and licensing | [COPYRIGHT.md](COPYRIGHT.md) |

AEVRIX follows an Open Core distribution strategy. The public documentation repository is not the proprietary engine source. Previously distributed packages retain their applicable license terms. No security certification or universal performance claim is implied.

---

<div align="center">

**AEVRIX** · Execution infrastructure for agentic systems

Copyright © 2026 Maher Daoud Brikci.

</div>
