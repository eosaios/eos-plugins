# EOS plugin development handbook

Verified on 2026-11-12. Written for plugin authors; you do not need to read the EOS implementation source. This describes a development approach verified against the source; the modules actually available follow the host version and capability declarations you use.

## Reading order

1. [Quickstart](QUICKSTART.md): build a Skills plugin from an empty directory, package it, check compatibility, then install and call it in the test market.
2. [Manifest and compatibility](MANIFEST.md): explains the manifest, permissions, configuration, target platforms, marketplace languages and the current capability boundary field by field.
3. [Module development](MODULES.md): inputs, outputs and complete examples for Skills, standalone pages and the SDK, native MCP, remote MCP and WASM.
4. [Debugging and troubleshooting](DEBUGGING.md): local checks, the page mock host, real Agent acceptance, logs and error handling.
5. [Upload, review and publish](PUBLISHING.md): what the author and the administrator each do, the real API, immutable versions, withdrawal and revocation.

## Confirm what is possible first

The current EOS Agent source provides Skills, trusted local-process MCP, fixed HTTPS MCP and WASM Components without WASI. Standalone pages are available only when the host actually reports `webview/v1` and `eos.ui.panel`; those are declared only after the macOS native isolation check passes, so you cannot promise Windows or Linux page support from this.

Task read/write, arbitrary file or network proxying, OAuth or secret proxying, cross-plugin export calls and server-side execution are not capabilities the current Agent publishes. `portable` means adapting by capability, not that every EOS product supports it. Design examples such as the Todo importer are not runnable templates.

The market can be browsed publicly; installing requires sign-in; uploading additionally requires an email allowlist and an approved publisher. There is no publisher self-registration API. Before your first test-market upload, ask the maintainers to confirm the namespace and environment.

## Tools and examples

`eos-plugin` is a packaging and validation tool, not an application installer. It has no `init`, `install`, `dev`, `watch` or `publish` subcommands, and the desktop app has no local-directory hot reload entry. Real installation goes through the test market's review and signing flow; see the [debugging path](DEBUGGING.md).

| Example directory | Purpose | Build |
| --- | --- | --- |
| `examples/hello-skills` | Plain text summarising skill | pack directly |
| `examples/notes-panel` | Ordinary configuration, private storage, single-file page | build package/ after npm ci |
| `examples/mcp-echo` | Native MCP that needs no Node or Python on the target machine | Cargo build, then copy into package/ |
| `examples/wasm-ack` | Smallest Component Model tool | pack directly; WAT is supported by the current executor |

The examples use the unregistered `tutorial` namespace and cannot be published as they are; replace every ID, name and cross-reference when developing your own plugin. The template licence covers the template files only and does not change the licence of the EOS platform itself.

## Next

Start with the [quickstart](QUICKSTART.md) to complete your first plugin; consult [module development](MODULES.md) when an existing plugin needs a new module. Before submitting for release, record the actual results against the [debugging acceptance checklist](DEBUGGING.md), then complete [upload and publish](PUBLISHING.md).
