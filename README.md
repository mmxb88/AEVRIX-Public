# AEVRIX

**Bounded program execution for AI agents and MCP clients.**

Copyright © 2026 Maher Daoud Brikci.

AEVRIX provides a local Model Context Protocol (MCP) server for bounded program execution, batch processing and static permission checks.

## Public package

- MCP identity: `io.github.mmxb88/aeverix`
- npm: [aeverix-mcp](https://www.npmjs.com/package/aeverix-mcp)
- Independent directory: [VerifyMCP](https://verifymcp.io/servers/mmxb88-aeverix/aeverix-mcp)
- Publisher: [mmxb88](https://github.com/mmxb88)

The public directory reports version 0.0.29. Check the npm registry and the package's own license and metadata before installing.

## MCP configuration

Example configuration for a compatible local stdio client:

```json
{
  "mcpServers": {
    "aevrix": {
      "command": "npx",
      "args": ["-y", "aeverix-mcp"]
    }
  }
}
```

Review the package and select a trusted version before execution.

## Tools

| Tool | Purpose |
| --- | --- |
| `aevrix_run` | Execute a bounded program |
| `aevrix_batch` | Process a batch of programs |
| `aevrix_check` | Perform static checks without program execution |

Bounded execution is not a guarantee of operating-system isolation or security certification.

## About this repository

This is the public project information and discovery repository, not the engine source repository. The private development repository and proprietary components are not distributed here. Published packages retain their own applicable license terms.

## Attribution

Copyright © 2026 Maher Daoud Brikci. See [COPYRIGHT.md](COPYRIGHT.md). For directory metadata see [DIRECTORY-SUBMISSION.md](DIRECTORY-SUBMISSION.md).
