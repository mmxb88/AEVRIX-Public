# AEVRIX MCP Core — integration guide

Public release 0.0.29 is a local stdio MCP server. Use a supported Node.js LTS release and inspect the package and license before execution.

```sh
npm install --ignore-scripts --save-exact aeverix-mcp@0.0.29
```

Connect a compatible local MCP client using the actual absolute launcher path:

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

VS Code uses the corresponding `servers` object and `type: "stdio"`. Check the installed server's tools/list response for authoritative schemas. Output is denied by default; a trusted host may explicitly add `--allow-emit` to launcher arguments. Static inspection does not require this grant. The agent cannot grant itself permissions.

The package bundles Linux x64, Windows x64 and macOS ARM64 binaries; native runtime evidence is documented for Linux x64, with other targets cross-built. Logical limits and cooperative cancellation are not a full OS sandbox. Public MCP is local; remote access is a separate development track.

[Package](https://www.npmjs.com/package/aeverix-mcp/v/0.0.29) · [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.mmxb88%2Faeverix/versions/0.0.29) · [Security](SECURITY.md)
