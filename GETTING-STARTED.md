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

## Public release evidence

- This guide pins `aeverix-mcp@0.0.29`. An unversioned install can select a different release.
- The public documentation repository is `mmxb88/AEVRIX-Public`. It is not the complete source used to build the packaged binaries, and it does not contain the proprietary engine. Use npm's integrity metadata to check the downloaded package; a matching digest is not a build-provenance attestation.
- The [VerifyMCP report](https://verifymcp.io/servers/mmxb88-aeverix/aeverix-mcp) labels its December 7 scan as version `0.0.29`. It observed `aevrix_check`, `aevrix_run` and `aevrix_batch`. The report did not verify build provenance. For actual inputs, defaults and limits, inspect `tools/list` on your installed version; do not apply a prior release's schema blindly.

### Verify the exact public archive before running it

Download the tarball without running package lifecycle scripts:

```sh
npm pack --ignore-scripts aeverix-mcp@0.0.29
```

Compare its SHA-256 with `8d5826af0e915e0c45b8492dcbf86fcfa3286a0f68bf38e9e8e889734ca09d8f` (7,016,841 bytes). The archive retrieved on December 8 also matched the npm registry’s SHA-512 SRI value. A digest verifies these bytes, not the source or build workflow. The registry and the tarball manifest for this version did not expose a `repository` field; npm did not advertise an attestation for this artifact. This page identifies the public documentation repository without claiming it built the binaries.

[Package](https://www.npmjs.com/package/aeverix-mcp/v/0.0.29) · [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.mmxb88%2Faeverix/versions/0.0.29) · [Security](SECURITY.md)
