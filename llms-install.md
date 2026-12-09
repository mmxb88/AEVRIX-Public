# AEVRIX MCP Core — agent installation guide

Scope: public local stdio package aeverix-mcp@0.0.29, not the proprietary engine source or hosted service. Read [GETTING-STARTED.md](GETTING-STARTED.md) and [SECURITY.md](SECURITY.md) first.

## Install for authorized local evaluation

Use a supported Node.js LTS release, a new user-owned directory, and no elevated privileges. Obtain the operator's approval before installing or editing any client configuration. Inspect package licensing before use. Do not install an unpinned newer version automatically.

1. Download using `npm pack --ignore-scripts aeverix-mcp@0.0.29`.
2. Verify the tarball SHA-256 is `8d5826af0e915e0c45b8492dcbf86fcfa3286a0f68bf38e9e8e889734ca09d8f` (7,016,841 bytes); stop if it differs. This confirms the archive bytes, not build provenance.
3. In the new directory install the verified archive: `npm install --ignore-scripts --save-exact ./aeverix-mcp-0.0.29.tgz`. This local-archive installation form is a proposed safe evaluation path, not a separately qualified client installation.
4. Resolve the actual absolute path to `node_modules/aeverix-mcp/launcher.cjs`. Do not invent paths or overwrite unrelated client settings. Merge the following entry into the client's existing configuration:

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

For VS Code use its `servers` map with `type: "stdio"`, according to the integration guide. No remote endpoint or authentication secret is required for the local package.

## Verify before use

- Start the local server with the operator-approved client. Check initialize and tools/list. Inspect the actual advertised schemas; use only a synthetic non-sensitive static-check example. The version-specific external report observed aevrix_check, aevrix_run and aevrix_batch.
- Do not add --allow-emit by default. The agent cannot grant itself host permissions. Logical execution limits are not a complete OS sandbox.
- Linux x64 has native runtime evidence; Windows x64 and macOS ARM64 are cross-built targets, not equivalent native qualification.
- Stop and report any failed handshake, tool schema mismatch, unexpected output or permission requirement. Do not bypass host trust or isolation restrictions.

Public references: [npm 0.0.29](https://www.npmjs.com/package/aeverix-mcp/v/0.0.29), [official MCP registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.mmxb88%2Faeverix/versions/0.0.29), [external VerifyMCP report](https://verifymcp.io/servers/mmxb88-aeverix/aeverix-mcp).

This guide derives from the documented public distribution. Cline end-to-end setup and marketplace acceptance have not been verified by this documentation change. Do not claim official catalog admission or expose private engine source.
