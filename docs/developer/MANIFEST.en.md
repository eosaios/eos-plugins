# Manifest, permissions and compatibility reference

The manifest is UTF-8 TOML with structure version `schemaVersion = 1`. It is capped at 1 MiB; unknown fields, duplicate keys and type errors are rejected. Do not use the old backend's `plugin.json` or the historical Agent `[tools]` manifest. A complete starter example is in the [quickstart](QUICKSTART.md).

## Top-level fields

| Field | Required | Current meaning |
| --- | --- | --- |
| `schemaVersion` | Yes | Fixed integer 1 |
| `[plugin]` | Yes | Identity, name, version, description, licence and resources |
| `[compatibility]` | Yes | Platform API version range, portable/targeted, application limits |
| `[[modules]]` | Yes | 1–64 modules |
| `[[permissions]]` | No | Host capability permissions referenced by modules by ID |
| `[configuration]` | No | Self-contained JSON Schema inside the package; holds no secrets |
| `[data]` | No | Plugin private data version and pure WASM migrations |
| `[[dependencies]]` | No | Version dependencies on plugins in the same market |
| `[[exports]]` | No | Contract extension points; the current Agent has no cross-plugin export call adapter |

`plugin.id` has the form `publisher.slug`, allowing only lowercase ASCII letters, digits and hyphens inside a segment, up to 128 characters in total; for example `acme.text-tools`. The publisher must equal the first segment of the ID. The name is at most 128 characters and the description at most 8192. The version is full SemVer and `+build` cannot be used to distinguish releases; `0.1.0-dev.1` is a prerelease and you cannot assume an ordinary version range accepts it. A stable version is best for a first onboarding test, to avoid confusing prerelease filtering with packaging errors.

Required metadata is `id/publisher/name/version/description/license`. Optional `homepage/repository` are descriptive only, and `icon` and `i18n` point at files inside the package. Declared files must exist.

`portable` forbids top-level applications; `targeted` requires a non-empty list, for example:

```toml
[compatibility]
platformApi = "^1.0.0"
scope = "targeted"
applications = [{ id = "eos-agent", version = ">=1.0.0" }]
```

The plugin scope and the install scope are different: the former is the range of applicable products, the latter is user, workspace or organisation install isolation. The current Agent offers only the user install scope; packages, authorisations and configuration are not shared automatically across applications, accounts or devices.

## modules fields

| Field | Required/default | Rule |
| --- | --- | --- |
| `id` | Required | Unique inside the plugin, lowercase alphanumerics and hyphens |
| `type` | Required | `skills/v1`, `mcp-stdio/v1`, `mcp-http/v1`, `wasm-component/v1`, `webview/v1` |
| `required` | Required bool | A true module must be compatible; a false module is chosen by the user |
| `activation` | Required | The structure accepts on-demand/on-command/on-event/on-startup; no subscribable event scheduling API is implemented today, see below |
| `requires` | Required array | `{capability, version}`; write `[]` when no capability is needed |
| `permissions` | Required array | References the top-level permission.id, not a capability ID; write `[]` when none is needed |
| `entry` | Required except for HTTP MCP | A path relative to the package; Skills use a directory |
| `endpoint` | Required for HTTP MCP | A fixed HTTPS URL; HTTP MCP forbids entry |
| `profile` | Required for stdio MCP | Only trusted-process runs today; sandboxed-process is incompatible |
| `world` | Required for WASM | Fixed `eos:plugin/component@1.0.0` |
| `args/env` | Default `[]/{}` | Fixed arguments and non-secret environment variables for stdio MCP; no configuration template interpolation today |
| `applications` | Default `[]` | The module's own optional application range; it grants no application capability |
| `contributions` | Default `[]` | Pages use `{kind,id,title}`; kind is panel/page/settings and id contains no dots or slashes |
| `limits` | Optional | memoryBytes/fuel/timeoutMs/concurrency; not every executor enforces every field |

An optional module is not selected automatically even when it is in the package; it activates only after the user ticks it. On install the current Agent registers the selected Skills, probes MCP and loads WASM tools, and shows pages when they are opened. `activation` provides no timer or arbitrary event subscription; `on-event/on-startup` is flagged by policy as requiring authorisation, so you cannot claim background task scheduling from it.

Limits enforced for WASM: memory default and cap 64 MiB, fuel default 1,000,000 and cap 10,000,000; a single call defaults to and is capped at 30 seconds, with 5 seconds for loading describe and for migration. Input and output are at most 1 MiB each. A new instance is created per call, so global memory cannot be used as persistent storage. `concurrency` is not currently a dependable per-module concurrency quota. Other modules must not treat limits as an operating-system sandbox promise.

## Capability requirements versus permissions

`requires` decides "can this host provide the feature"; `permissions` decides "which features the module asks to call". Declaring requires does not create an authorisation, and confirming a permission does not implement a capability that does not exist.

The Agent capabilities that can be declared today:

| Capability | Version | Usage |
| --- | --- | --- |
| `eos.ai.skills` | 1.0.0 | Skills registration; page/WASM invoke may only target the current plugin namespace |
| `eos.ai.skills.tool-policy` | 1.0.0 | Enforces allowed-tools limits when a skill is called explicitly |
| `eos.ui.panel` | 1.0.0 | Declared only by hosts that actually enable native page isolation |

For example, a page asking to activate its own skill:

```toml
[[permissions]]
id = "invoke-summary"
capability = "eos.ai.skills"
actions = ["invoke"]
resources = { skills = ["tutorial.hello-skills/writing/summarize"] }
reason = "Enable the summary skill inside the current plugin"
```

The matching page module needs `permissions = ["invoke-summary"]` and must declare requires. The resource name is the full skill name; an empty resource object `{}` allows skills inside this plugin's namespace, while a non-empty object supports only one `skills` array matched exactly by full name. Wildcards, other keys and cross-plugin calls are not supported.

SDK call parameters and return values are in the [module handbook](MODULES.md). Invoke here selects and activates a skill; it is not a model completion request and returns no AI-generated text.

## Ordinary configuration

```toml
[configuration]
schema = "schemas/config.json"
```

```json
{
  "type": "object",
  "properties": { "title": { "type": "string", "maxLength": 80 } },
  "required": ["title"],
  "additionalProperties": false
}
```

The Schema must be a JSON object inside the package, at most 1 MiB, and `$ref` may only reference local definitions starting with `#`. The install dialog takes JSON; Schema defaults are not filled in automatically. Pages read it with `configuration.get` and WASM with `host.call("eos.plugin.configuration", "get", "{}")`. Ordinary configuration is not currently injected into Skills text, MCP args/env or endpoints.

Declaring credentials requires the `eos.credentials.<kind>` capability, which the current Agent does not provide. Do not put API keys into ordinary configuration, env, the package, pages or logs.

## Private data and migration

A page's storage is an **install-level** private JSON key-value object shared by the selected page modules; it is not isolated per module. Keys are at most 256 bytes and total serialised data at most 1 MiB. Uninstalling keeps data by default and disabling does not clear it. Do not read or write the plugin manager's disk files to debug data.

```toml
[data]
version = 1
migrations = [{ fromVersion = 0, toVersion = 1, module = "migrate-data" }]
```

The current Schema accepts only version and migrations, with no recovery field; the runtime relies on transactional snapshots for recovery. A migration module must be a WASM module in the manifest, each step moves forward and does not exceed the target data version, and the migration call is `invoke("migrate", {fromVersion,toVersion,data} as a JSON string)`, returning the upgraded **data object** as JSON; when no data has been saved, input.data may be null. Each migration record needs a different module ID (the parser rejects duplicate migration modules). Authorisation is cleared during migration and external business side effects are not allowed; a missing migration path, an invalid return, a crash or a downgrade all fail. Save v0 data in a test installation first, then upgrade and check the retained fields; verifying only a fresh install is not enough.

## Package and artifact targets

A `.eos-plugin` is a tar.gz whose root must contain plugin.toml, README.md, LICENSE and every declared entry. It cannot contain symlinks or hard links, device files, absolute paths, `..`, backslashes, drive letters, reserved device file names, case or Unicode normalisation collisions, or special permission bits. Default caps: 200 MiB compressed, 500 MiB extracted, 200 MiB per file, 10,000 archive entries and 16 path levels.

The upload target is not a manifest field; it is declared separately in the upload request:

```json
{"os":"any","arch":"any","abis":["skills/v1@1.0.0"]}
```

Native packages declare the machine, such as `linux/aarch64` or `windows/x86_64`. **The current Core reports `os: "macos"` on macOS**, so uploads use macos; the architecture is aarch64/x86_64, not arm64/amd64. An exact target wins over any/any; several matches at the same priority are rejected. abis are executor `type@abi`, not WIT worlds; every listed entry must exist on the host, so do not put an optional page's ABI into a general artifact that should also support hosts without pages.

All targets of one release need byte-identical plugin.toml and the same marketplace language projection; even changing line endings changes the manifest digest. One target tuple has only one artifact. Dependencies are currently resolved server-side and pinned into the install plan; `dependency-lock.json` is required by the target specification, but the current package reader does not enforce it and does not resolve dependencies from it. Do not treat it as an active locking mechanism; start from a dependency-free template and take dependency versions from the confirmed plan.

## Marketplace languages

```toml
[plugin.i18n]
zh = "i18n/zh.json"
en = "i18n/en.json"
```

```json
{"$eos.marketplace":{"schemaVersion":1,"name":"Three-point summary","description":"Organise the input into three bullet points"}}
```

Language keys use canonical lowercase, for example zh, en, pt-br. At most 32 projections; each display resource at most 16 KiB; name at most 256 UTF-8 bytes and description at most 8192 bytes, with no blank values, control characters, duplicate or unknown reserved fields. Ordinary UI JSON keys may coexist and are not translated automatically. CLI validate currently checks that the resources exist but not the marketplace projection content; the server checks strictly at upload. Changing the marketplace name or description needs a new version uploaded for review and signing; historical packages cannot be modified.
