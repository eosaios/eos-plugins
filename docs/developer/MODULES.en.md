# Module development handbook

The examples below are all in the repository `examples/` and use a demo publisher. Complete the [quickstart](QUICKSTART.md) first, then add modules as needed. A plugin may contain several kinds of module; whether it can be installed still depends on the real host descriptor and the artifact target.

## Skills: prompts and knowledge

The layout is `skills/<local-name>/SKILL.md` and the module entry points at `skills`. The host scans only SKILL.md files in subdirectories and does not treat `skills/SKILL.md` as a skill. Give each skill its own directory and a unique name.

Frontmatter uses simple single-line key-value pairs, not a full YAML engine:

```markdown
---
name: summarize
description: Organise the text the user provides into three bullet points.
short-description: Three-point summary
allowed-tools: []
user-invocable: true
disable-model-invocation: false
argument-hint: text to summarise
---

Write the explicit processing steps, factual boundaries and output format here.
```

name must be non-empty; a description should always be provided; booleans are true/false; do not use multi-line YAML, anchors or list blocks. tags is comma-separated text. `allowed-tools` may be `[]`, `[read_file, shell_exec]` or a comma-separated list; duplicate or invalid declarations stop the skill from loading. Tool names must come from the target host; declaring them only narrows and cannot add permissions the host does not have.

| allowed-tools | Behaviour on an explicit skill call |
| --- | --- |
| Omitted | Inherits the tool policy already in force this turn |
| `[]` | No tools this turn; both the model catalogue and the execution entry are restricted, and continuations keep that |
| Non-empty list | Intersected with the permissions already in force this turn |

Whenever you rely on that policy, the module's requires must include `eos.ai.skills.tool-policy ^1.0.0`. Writing "do not use tools" in the prompt body is not a host restriction.

After installation the full name is `pluginId/moduleId/frontmatter.name`, for example `tutorial.hello-skills/writing/summarize`. Select the full skill name explicitly when testing, rather than relying on a natural-language name to trigger it. A skill does not automatically run adjacent scripts, read references or gain file permissions.

## Standalone page: one HTML file and a message port

The current host reads the entry's HTML string and puts it into a sandboxed iframe through `srcdoc`. The CSP allows only inline scripts and styles and data images and fonts, and forbids network access and forms. **No relative asset server is provided**; ordinary Vite output such as `/assets/*.js`, external CSS, dynamic import and CDN dependencies cannot run directly. Inline every dependency and the SDK into a single HTML file, with the entry at most 4 MiB.

The SDK is named `@eos/plugin-sdk`; its package.json is currently private, so do not run `npm install @eos/plugin-sdk` and assume npm has a usable publication. The examples build by referencing `sdk/typescript/src/client.ts` from the repository and inlining it. End users of the plugin need neither the repository nor Node.

```toml
[[modules]]
id = "panel"
type = "webview/v1"
required = true
entry = "ui/index.html"
activation = "on-command"
requires = [{ capability = "eos.ui.panel", version = "^1.0.0" }]
permissions = []
contributions = [{ kind = "panel", id = "notes", title = "Notes" }]
```

Usage in source (bundled by the build tool):

```ts
import { connectPlugin } from "../../../sdk/typescript/src/client";

const client = await connectPlugin();
const config = await client.request<{ title: string }>("configuration.get");
await client.request("storage.set", { key: "draft", value: "hello" });
const draft = await client.request<string | null>("storage.get", { key: "draft" });
await client.request("storage.delete", { key: "draft" });
// Close the port when the page is destroyed or on your own exit path.
window.addEventListener("pagehide", () => client.close());
```

### Current SDK methods

| request(method, params) | Success result | Notes |
| --- | --- | --- |
| configuration.get, `{}` | Install configuration JSON | Usually `{}` when nothing is configured |
| storage.get, `{key}` | Value or null | key is non-empty, at most 256 bytes |
| storage.set, `{key,value}` | null | value must be JSON-serialisable; total install data 1 MiB |
| storage.delete, `{key}` | null | Succeeds even for a key that does not exist |
| capability.invoke, see below | JSON defined by the capability | The module must declare the permission and be authorised |
| log, any JSON | `{accepted:true}` | Currently only confirms receipt, not a queryable persistent log service |

A failed SDK promise is an Error whose message carries the host error text; there is no stable typed error.code object today. The handshake times out after 10 seconds, requests after 30 seconds, with at most 10 outstanding requests and messages of about 1 MiB; the host also enforces 10 messages per second. Dropped messages may surface as timeouts, so debounce saves sensibly rather than turning every keystroke into a storage call.

The handshake nonce is injected by the host; the page only receives the dedicated MessagePort passed from the parent window. A plugin cannot access account tokens, the host DOM, the Wails/Tauri native bridge or any file system. Opening package/ui/index.html on its own reports PLUGIN_HOST_REQUIRED; debug pages with the mock host below.

### Complete page example

The commands below start from the repository root; Node 22 is the version used for this verification:

```sh
cd examples/notes-panel
npm ci
npm run build
cd ../..
mkdir -p ../plugin-artifacts
cargo run --locked -p eos-plugin-cli -- pack examples/notes-panel/package ../plugin-artifacts/notes-panel-0.1.0.eos-plugin
cargo run --locked -p eos-plugin-cli -- validate ../plugin-artifacts/notes-panel-0.1.0.eos-plugin
```

`package/` holds only the release resources; development source, npm dependencies and the mock host stay outside. At install fill in `{"title":"My notes"}`. Click "Open notes", type content and save; closing and reopening should keep it. Without a title the configuration check fails, and Schema defaults are not applied automatically.

For local development run this from the repository root:

```sh
python3 -m http.server 8765 --bind 127.0.0.1 --directory examples/notes-panel
```

Open `http://127.0.0.1:8765/dev-host.html`. The mock host uses the same iframe sandbox and CSP and the real SDK, and provides demo configuration and storage; **data is kept only in that page session's memory and resets on refresh, so it cannot verify native bridge isolation, real authorisation or persistence**. After changing TS, build again and refresh the page; nothing is written to production data.

### Calling your own skill

After adding a Skills module and a [permission declaration](MANIFEST.md) to the same plugin:

```ts
await client.request("capability.invoke", {
  capability: "eos.ai.skills",
  operation: "invoke",
  input: { name: "tutorial.hello-skills/writing/summarize", arguments: "text to summarise" }
});
```

The name must belong to the current plugin. This returns a skill activation result, **not model summary text**; the presence of `arguments` also does not mean the host started a new conversation turn for the page. A UI flow that needs model output must be given a capability by the host separately; it cannot bypass the SDK and call the model with the account directly.

## Local MCP: a fixed native entry

```toml
[[modules]]
id = "echo"
type = "mcp-stdio/v1"
profile = "trusted-process"
required = true
entry = "native/echo"
activation = "on-demand"
requires = []
permissions = []
args = []
env = {}
```

entry is an actual executable inside the package, not a system command, an npm package name or a shell expression. Unix needs the execute bit; Windows uses the real `.exe` path. The host clears the inherited environment, sets the working directory to the executable's parent and passes args/env; it does not interpolate strings such as `{pluginDir}` or `${config.foo}`. Do not depend on the target machine's PATH, Python, Node or sign-in environment. When publishing a native executable, ship the target platform's runtime dependencies with the package and respect the package's no-links limit.

trusted-process runs with the current user's permissions and can access local resources directly; `permissions=[]` does not turn it into a sandbox. Installing shows this authorisation, and starting MCP probes initialize/tools/list, so even with on-demand you should not produce business side effects during process start or handshake. Actual tool calls still go through Agent's tool approvals.

stdio uses one JSON-RPC message per line, and stdout may only carry the protocol; do not write diagnostics to stdout. The current host discards that MCP subprocess's stderr, so for local troubleshooting run it independently first or reproduce with synthetic input, and do not promise the subprocess stderr can be found in eos-core.log.

The compilable example `examples/mcp-echo` needs no script interpreter on the target machine:

```sh
cargo build --locked --manifest-path examples/mcp-echo/Cargo.toml --release
python3 examples/mcp-echo/stage.py
cargo run --locked -p eos-plugin-cli -- pack examples/mcp-echo/package ../plugin-artifacts/mcp-echo-0.1.0.eos-plugin
python3 examples/mcp-echo/smoke.py
```

stage.py only copies the binary built on this machine to `native/echo.exe` in the release directory, keeping that name on Unix as well so the manifest stays consistent across platforms; it does not cross-compile. smoke.py sends initialize, tools/list and tools/call and must get `echo:hello`. Upload for the OS and architecture actually compiled; it cannot be marked any/any. A multi-platform release must keep the same manifest bytes; you may use one in-package file name for every platform and let the build guarantee the executable format, or design separate fixed wrapper entries; do not upload Windows and Unix packages with different manifests under the same release.

## Remote MCP: a fixed HTTPS service

```toml
[[modules]]
id = "remote"
type = "mcp-http/v1"
required = true
endpoint = "https://your-mcp.example.com/mcp"
activation = "on-demand"
requires = []
permissions = []
```

Replace the example domain with a real service you manage. The current transport is streamable-http, and private network addresses, redirects, usernames or passwords in the URL and implicit environment proxies are forbidden; the address is pinned after DNS resolution. Plain HTTP or localhost MCP does not work with the current executor; the fact that an ordinary browser can open it does not mean the MCP protocol works.

The current Agent has no OAuth or secret proxy; this template suits a controlled HTTPS service that needs no private credentials. Do not work around it by stuffing tokens into the URL or env. The remote service's permissions, retained data and costs are its own responsibility.

## WASM Component: a pure computation tool

It requires a **Component Model component**, not an ordinary Core WASM module and not the old extension's WASI plugin. The WIT is fixed:

```wit
package eos:plugin@1.0.0;
interface host {
  call: func(capability: string, operation: string, input: string) -> result<string, string>;
}
world component {
  import host;
  export describe: func() -> string;
  export invoke: func(method: string, input: string) -> result<string, string>;
}
```

The current executor provides no WASI imports; the build output must match this world, and you cannot open up host permissions just to make wasi:filesystem or wasi:cli imports pass. A component that never calls the host may omit the host import.

`describe()` returns a JSON string:

```json
{"tools":[{"name":"ack","description":"Return an acknowledgement","inputSchema":{"type":"object","additionalProperties":false}}]}
```

1–32 tools; a name is 1–32 ASCII letters, digits or underscores; inputSchema is an object; the top level accepts only tools, and each entry accepts only name, description and inputSchema; unknown fields are rejected. `invoke("ack", "{}")` returns `ok("{\"ok\":true}")`, or an error string. Successful content must be valid JSON. The host generates tool names carrying install and generation digests, which change after an update, so do not hardcode the full tool name.

The template `examples/wasm-ack` uses a readable `.wat` component and needs no extra component toolchain; the canonical ABI memory layout for describe/invoke is already written:

```sh
cargo run --locked -p eos-plugin-cli -- pack examples/wasm-ack ../plugin-artifacts/wasm-ack-0.1.0.eos-plugin
cargo run --locked -p eos-plugin-cli -- validate ../plugin-artifacts/wasm-ack-0.1.0.eos-plugin
```

After installation you should find the plugin's ack tool in the tool catalogue and get `{"ok":true}`. When turning the tool into real business logic, you implement input parsing, errors and output; the instance is rebuilt on every call, and resource limits are in the [manifest reference](MANIFEST.md). pack and validate alone do not verify the WIT or describe; you must run the [runtime acceptance](DEBUGGING.md).

WASM can read ordinary configuration through host.call; calling eos.ai.skills/invoke needs a permission and returns a skill activation confirmation. Migration uses method=migrate; contracts and test requirements are in [data migration](MANIFEST.md). No general file system, arbitrary network or inter-plugin RPC is provided today.
