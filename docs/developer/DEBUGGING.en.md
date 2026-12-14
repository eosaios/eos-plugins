# Debugging and troubleshooting

Work in this order: package check → module local check → real install in the test market → upgrade and lifecycle acceptance. At each step record the input, the actual output and the host version; success at one layer does not replace the next.

## The development loop available today

| Stage | Operation | What it proves |
| --- | --- | --- |
| Offline packaging | CLI pack + validate | Structure, paths, manifest and configuration Schema are readable |
| Offline compatibility | CLI compatibility + HostDescriptor | The selected modules match the declared capabilities; excludes artifact selection and signing |
| Module debugging | Page mock host, native MCP smoke | The module responds to controlled local input |
| Test market | Upload, review and sign, install in the same-environment Agent | Download, verification, authorisation, real execution and registration |
| Release acceptance | Real user calls, upgrade, restart, disable and uninstall | The complete flow usable by a user |

There is no `eos-plugin install ./dir`, Git URL install, drag-and-drop package import, watch hot reload or "skip signature" switch. The old `plugin/install` RPC is retired; old code and templates may still exist, but cannot be taken as a current entry. `init-dev` generates isolated test signing material; it does not start the market, approve publishers, install packages or configure the desktop app.

If you cannot reach the test market maintainers you can still finish offline package and module development, but you cannot mark it "installed through Agent". The next step is to give the maintainers the package, targets, manifest and acceptance steps, and close the loop in the test environment per the [publishing guide](PUBLISHING.md).

## All CLI commands

From the repository root use `cargo run --locked -p eos-plugin-cli -- <command>`; after compiling, the binary commands are:

```text
eos-plugin version
eos-plugin pack <directory> <output.eos-plugin>
eos-plugin validate <artifact.eos-plugin>
eos-plugin compatibility <artifact.eos-plugin> <host.json> [optional-module-id ...]
eos-plugin inventory <explicit-legacy-root>
eos-plugin init-dev <new-isolated-directory>
eos-plugin sign <root.json> <targets-dir> <metadata-dir> <revision> <key-path> <key-path> ...
```

The current `--help` returns only short usage, not full help. version returns the tool version (1.0.0 by default) and says nothing about the host or manifest version. inventory only takes stock of old manifests; it does not execute, migrate or delete. init-dev and sign are platform maintenance tools; ordinary authors do not need a signing private key.

The optional module arguments to compatibility are positional module IDs, for example:

```sh
cargo run --locked -p eos-plugin-cli -- compatibility ../plugin-artifacts/fixture.eos-plugin examples/hosts/skills.json panel
```

Required modules are selected automatically. When an optional module is not selected, an incompatibility may appear only in unavailableModules and does not make the whole result incompatible; once selected it fails. Exit code 0 still requires checking the JSON. authorization-required also does not mean the user has already agreed.

## Getting the real host descriptor and diagnostics

Ordinary authors can send compatibility errors and the version from the app's "About" to the maintainers. The internal trusted shell provides:

```text
PluginMarketCall("host", "{}")
PluginMarketCall("diagnose", "{}")
```

host returns the HostDescriptor; diagnose returns `{host,installations}`. These are application integration interfaces, **not shell commands, plugin page SDK methods or browser console globals**. Plugin pages cannot fetch this data themselves today, and the GUI has no one-click export. Maintainers should export host.json through their own test shell, remove user identifiers, configuration and local material from installations before sharing, and never pass out the internal MarketAccess account token.

An example of HostDescriptor fields is in `examples/hosts/skills.json`; the real applicationId, environmentId, hostVersion, executors, capabilities and uiSlots follow the current app. A compatible verdict from the synthetic descriptor does not prove the real host works.

## Module local checks

- **Skills**: check the frontmatter on the first line and at the end of SKILL.md, a non-empty name, single-line fields and the tool policy; state the full skill name explicitly. pack does not parse the skill body. After installing on the real host, confirm the skill appears in the list and then call it explicitly.
- **Pages**: run the notes-panel dev-host.html per the [module handbook](MODULES.md); watch the browser console for JS exceptions and CSP errors; after saving, close and reopen the page to check the content. The mock host covers only SDK messages and UI; verify isolation and persistence in the real Agent.
- **MCP stdio**: run examples/mcp-echo/smoke.py; check the three-step protocol replies and exit behaviour. Confirm stdout has no logs, the binary architecture is right, the execute bit is kept and nothing depends on inherited environment. During real Agent installation, a failed MCP probe fails the install.
- **MCP HTTP**: verify the HTTPS MCP protocol, DNS and certificate from the target device; testing only HTTP 200 is not enough. Services that redirect, sit on a private network or need OAuth do not fit the current template.
- **WASM**: pack does not compile the component. Start from the wasm-ack control example, then look up the tool catalogue in the test Agent and actually run it. Core WASM/WASI modules are not interchangeable with Component Model.

## Logs and install state

Agent's Settings → About shows the log directory and "Open log folder". The actual directory may vary by channel and user settings; the Core log is `core/eos-core.log` in the chosen directory. For a temporary local launch you can set `EOS_LOG_LEVEL=debug`; do not write tokens, user text or private configuration into logs. MCP subprocess stderr is not currently dumped into the Core log, and the SDK log only confirms receipt.

Core plugin state lives under `$EOS_HOME/plugin-platform/<environment>` by default, or `~/.eos/plugin-platform/<environment>` when EOS_HOME is unset. The Dev desktop has its own channel state directory and sets EOS_HOME. Do not modify HOME, copy production state into Dev, or hand-edit install JSON or caches to "fix" things. Disabling, uninstalling and re-preparing an install go through the app's management entry. There is no general author log aggregation panel today.

## Common problems

| Symptom or error | Check first | Handling |
| --- | --- | --- |
| SCHEMA_INVALID | Spelling, unknown fields, publisher, required arrays, entry | Fix against the current manifest example; later TOML fields belong to the nearest table |
| missing module entry | Whether Skills has a subdirectory and SKILL.md; whether the page or binary was built | Package only package/ after building |
| ARCHIVE_UNSAFE | Symlinks, paths, name collisions, special files | Stage a directory of ordinary files and pack again |
| CONFIGURATION_INVALID | Missing required, type or extra fields, Schema | Fill real JSON on the install confirmation page; defaults are not auto-filled |
| compatible but install incompatible | ABI, real OS/architecture, artifact target | The compatibility command alone does not select a market artifact; check the target declaration |
| CAPABILITY/EXECUTOR_UNSUPPORTED | host.json versus the actual build | Narrow the feature or use a host that really implements the capability |
| ISOLATION_UNAVAILABLE | sandboxed-process or page isolation not enabled | stdio supports only trusted-process today; pages follow the real declaration |
| ACTIVATION_FAILED | MCP start, component ABI, valid Skills | Check the module independently first, then read the Core failure detail; do not treat a successful pack as a successful run |
| PLUGIN_HOST_REQUIRED | Opening the standalone HTML directly | Use the demo dev-host or a real Agent page |
| PLUGIN_HANDSHAKE_TIMEOUT | Whether the SDK registered its listener first; whether the page is inlined | Check the build and CSP; do not await a network resource that does not exist during load |
| PLUGIN_REQUEST_TIMEOUT | Too many calls, oversized messages, expired port | Rate-limit, debounce and shrink messages; close the old port before reopening the page |
| Page blank or unstyled | Relative script/src, external CSS, fetch, dynamic import | Inline a single file; disable remote dependencies |
| METHOD_NOT_FOUND | An SDK method name or a call to an old RPC | Use the request methods listed in MODULES |
| GRANT_REVOKED | Whether the permission is referenced by this module; skill scope; generation | Reconfirm a legitimate plan and reopen the page; do not reuse an old generation's port |
| MARKET_UNCONFIGURED | Environment, public test root, market enabled | Ask the environment maintainers to configure it; this is not a package format problem |
| UPLOAD_FORBIDDEN | Active account and the upload email allowlist | Ask the maintainers for authorisation; an administrator identity does not automatically allow uploads |
| NOT_FOUND_OR_FORBIDDEN | Whether the publisher is approved; whether the package is published; sign-in | Tell the maintainers the exact stage; do not bypass by changing the official publisher |
| RESOURCE_CONFLICT | ID/version already exists or revision expired | Repack as a new version; refresh the record before state operations |
| PLAN_CHANGED/PLAN_EXPIRED | Plan digest, catalogue policy, time | Prepare and confirm again; do not reuse the old planDigest |
| SIGNATURE_INVALID/METADATA_EXPIRED | Environment, public key root, signature catalogue freshness | Have the maintainers repair the trust chain or renew; do not skip verification |
| POLICY_LEASE_EXPIRED | Offline duration, account session | Go online to refresh the authorisation; the longest lease is 24 hours |
| CLOCK_ROLLBACK | System clock rolled back | Correct the system time and go online |
| MIGRATION_FAILED/MIGRATION_REQUIRED | Migration chain and the old data version | Reproduce on test data and ship a new version after fixing; do not overwrite data directly |

## Real acceptance before release

1. Record the source commit, plugin version, package SHA-256, manifest digest, artifact targets, Agent version and the actual HostDescriptor.
2. Confirm permissions and configuration on a new account and a new install; test optional modules both unselected and selected.
3. Call Skills explicitly and verify the content boundaries; actually call MCP/WASM and check the results; for pages verify configuration reading, saving and reopening.
4. Wrong input, denied permissions and an unavailable remote must show errors; authorisation must not silently widen and the execution mode must not switch.
5. After disabling, the entry cannot be called; enabling and restarting restore correctly; switching accounts shows no old account authorisation or data; after uninstalling no skill, tool or page remains.
6. Install an old version and write synthetic data first, then upgrade; widening permissions needs reconfirmation, and a failure must not break the old install; verify successful and failed data migration recovery, and that a downgrade is refused.
7. Verify withdrawal and security revocation in an **isolated test market**: withdrawal stops new installs while existing leases keep running; revocation blocks execution after policy sync or lease expiry. The app has a 4-minute heartbeat and plugin pages refresh every 5 minutes; offline revocation cannot be guaranteed immediately.

The repository's automated acceptance scripts verify static examples, CLI verdicts, the three-step MCP protocol and the page build; the real Agent, model results, native WebView and server-side chain need separate evidence per the steps above. Do not write "production acceptance passed" because the mock host showed success.
