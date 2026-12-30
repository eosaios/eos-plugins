# Upload, review and publish

The author prepares the package and acceptance material; an account cleared for upload submits it; an administrator reviews, signs and publishes. Authors do not need the platform signing private key, and cannot make production clients trust a package using a public key shipped inside it.

## 1. Confirm before the first release

- The maintainers have approved the publisher namespace and confirmed you may use that identity; there is no self-registration or member authorisation page or API today. The upload service checks whether the publisher is approved, but an allowlisted identity is not proof of per-publisher ownership verification; an administrator must check the origin and namespace manually.
- The current account is active and its email is in the target environment's `EOS_PLUGIN_MARKET_UPLOAD_EMAILS`. Administrators must also satisfy the upload allowlist.
- It is clear whether this is the test or the production market; account, data, signing root and app environment all match. The web market entry is provided by the maintainers; the entry configuration for a separate production market is in the repository README, but this handbook does not prove which version the current server runs.
- Acceptance for this stage is complete per the [debugging docs](DEBUGGING.md). Verify the first Agent install in an isolated test market after review and publication; do not test random packages in the production market.

## 2. Freeze the release directory and artifacts

Update plugin.version; pack and validate; keep the original package and do not rebuild to replace it after uploading. Example commands:

```sh
mkdir -p ../plugin-artifacts
cargo run --locked -p eos-plugin-cli -- pack examples/hello-skills ../plugin-artifacts/hello-skills-0.1.0.eos-plugin
cargo run --locked -p eos-plugin-cli -- validate ../plugin-artifacts/hello-skills-0.1.0.eos-plugin
python3 - <<'PY'
import hashlib
from pathlib import Path
p = Path('../plugin-artifacts/hello-skills-0.1.0.eos-plugin')
print(hashlib.sha256(p.read_bytes()).hexdigest(), p.name)
PY
```

The example tutorial identity is for local use only; change it to the approved ID before uploading. One upload carries at most 8 artifacts, and the HTTP multipart request is capped at 200 MiB in total including framing overhead, so the actual file total should be slightly smaller; each package is still bound by the runtime's 200 MiB compressed cap.

The same ID/version cannot be overwritten, and **a validated but unpublished version also occupies the version number**. Upload all targets of several platforms in one go, with byte-identical plugin.toml. Each package field pairs positionally with the targets array. Target syntax is in [artifact targets](MANIFEST.md).

## 3. Upload through the web page

1. Sign in to the market of the target environment the maintainers provide.
2. When your account may upload, use the upload entry and select the `.eos-plugin` file.
3. Choose the OS and architecture for each file and fill in the ABI JSON array; pure Skills is `["skills/v1@1.0.0"]`. Native packages use the real compiled target; do not mark them generic.
4. Submit and save the returned ID, version, manifestDigest, each artifact.digest, revision and status.
5. On success the status is `validated` (pending review); it does not appear in the public catalogue immediately.

The admin backend's upload page also works, but the current backend upload UI has no ABI editing field and defaults to abis=[]. To set an ABI explicitly, use the standalone market upload page or the API below. Do not assume the target ABI was detected automatically just because "the backend upload succeeded".

## 4. Upload API

These are the current routes, all relative to the **account API origin**, not the standalone market's static web address. A successful response is `{"data":...}` and a failure is `{"error":{"code","message","details","retryable"}}`.

| Method and path | Identity | Content |
| --- | --- | --- |
| GET `/api/v1/plugin-market/upload-access` | Account Bearer | data is bool |
| POST `/api/v1/plugin-market/uploads` | Account Bearer + upload allowlist | multipart package (repeatable) and targets JSON |
| GET `/api/v1/admin/plugin-market` | Administrator | data.releases is an array of records, each containing a release |
| POST `/api/v1/admin/plugin-market/uploads` | Administrator entry and upload allowlist | Same as the ordinary upload |
| POST `/api/v1/admin/plugin-market/releases/{id}/{version}/review` | Administrator | JSON `{revision}` |
| POST `.../{id}/{version}/publish` | Administrator | JSON `{revision}`; signing may take time |
| POST `.../{id}/{version}/withdraw` | Administrator | Ordinary withdrawal, JSON `{revision}` |
| POST `.../{id}/{version}/revoke` | Administrator | Security revocation, JSON `{revision}` |

Below is the command template for a normal upload. The account API origin is provided by the maintainers for the target environment; internal test steps, the test-environment entry and test accounts are also provided by the maintainers and are not written into this public document. Get the account token through the existing sign-in flow and keep it in a header file readable only by the current user; do not print or commit it, and do not copy tokens from web localStorage into shared logs. The web entry for a separate production market is in the repository README.

```sh
# headers.txt contains Authorization: Bearer <current account token>
# Have the maintainers create this file securely, and keep its permissions user-only.
# Set EOS_PLUGIN_API_ORIGIN to the account API origin the maintainers provide for the target environment.
: "${EOS_PLUGIN_API_ORIGIN:?Ask the maintainers for the target environment account API origin}"
curl --fail-with-body --silent --show-error \
  --header @../plugin-artifacts/headers.txt \
  "$EOS_PLUGIN_API_ORIGIN/api/v1/plugin-market/upload-access"

curl --fail-with-body --silent --show-error \
  --header @../plugin-artifacts/headers.txt \
  --form 'package=@../plugin-artifacts/hello-skills-0.1.0.eos-plugin' \
  --form 'targets=[{"os":"any","arch":"any","abis":["skills/v1@1.0.0"]}]' \
  "$EOS_PLUGIN_API_ORIGIN/api/v1/plugin-market/uploads" \
  --output ../plugin-artifacts/upload-receipt.json
```

The upload and admin APIs do not require X-Plugin-Market-Session; do not confuse an application runtime session with upload permission. After a network interruption, check whether a record was already created before blindly re-uploading; a duplicate version should return RESOURCE_CONFLICT. A corrected package needs a new version.

## 5. Administrator review and signing

The admin backend's "Plugin market" shows manifests, permissions, pinned artifacts and digests. Review is not an automatic security scan: the current implementation performs format validation and human review, with no general malware scanning, SBOM build or per-user publisher membership verification, so the reviewer must check author ownership, native programs, network endpoints, licences, pinned dependencies and acceptance evidence.

The current state transitions:

```text
upload and validate -> validated -> review -> approved -> publish -> published
published -> withdraw -> withdrawn -> publish -> published (same bytes)
approved / published / withdrawn -> revoke -> revoked (terminal, cannot be restored directly)
```

There is currently no author API to create a draft, validate separately, reject, delete a version, change channels or change the audience. Do not call those operations against the old SPEC's target routes.

Backend buttons carry the current revision. With the API, first GET the admin catalogue to read release.revision, then review, and use the new revision returned by review to publish. For example (replace id/version with real values and take revision from the live response):

```sh
curl --fail-with-body --silent --show-error \
  --header @../plugin-artifacts/admin-headers.txt \
  --header 'Content-Type: application/json' \
  --data '{"revision":1}' \
  "$EOS_PLUGIN_API_ORIGIN/api/v1/admin/plugin-market/releases/acme.summary/0.1.0/review"

curl --fail-with-body --silent --show-error --max-time 120 \
  --header @../plugin-artifacts/admin-headers.txt \
  --header 'Content-Type: application/json' \
  --data '{"revision":2}' \
  "$EOS_PLUGIN_API_ORIGIN/api/v1/admin/plugin-market/releases/acme.summary/0.1.0/publish"
```

This is an administrator template, not a way for authors to raise their own permissions. On RESOURCE_CONFLICT, refresh the record and reassess; do not retry an old revision. Signing uses a configured separate worker process and the platform trust chain; CLI sign is not an author publishing API.

## 6. Verify after publishing

1. Check GET `/api/v1/plugin-market/plugins/{id}` or the public list to confirm the version and digest; the ordinary public catalogue only shows published entries.
2. In the same-environment Agent, search, prepare, check permissions and configuration, confirm the install and actually call it. A web download is not an install, and downloading a local file does not execute the plugin.
3. The web "Install in EOS Agent" carries a pinned version and digest; the host re-verifies the plan. It does not switch a test package to production automatically.
4. Keep the release receipt, hashes, targets, host build and acceptance results. A production release needs its own authorisation for that scope; writing this document or completing tests does not authorise it automatically.

Normal upgrades ship a new SemVer through the same flow. A package-only rollback requires the old version to still be trusted, its authorisation valid and its data recoverable; there is no author channel pointer API today. A data version downgrade is refused, so a one-click rollback cannot always be promised.

Ordinary withdrawal stops new resolution without killing existing leases immediately; security revocation blocks activation and closes managed instances after online policy sync or offline lease expiry. External side effects already produced by a running trusted process or remote service cannot be undone. Fixing a revoked version needs a new version, a new review and signing.

## Install-side interfaces, for environment maintainers to check

Installation is handled by Agent; authors normally do not call these APIs by hand:

| Method and path | Notes |
| --- | --- |
| GET `/api/v1/plugin-market/catalog` | Anonymous published raw catalogue |
| GET `/api/v1/plugin-market/plugins` | Anonymous web list; GET `plugins/{id}` is the detail |
| POST `/api/v1/plugin-market/search` | Anonymous search and compatibility by HostDescriptor |
| POST `/api/v1/plugin-market/sessions` | Account Bearer + `{applicationId}`, creates a 5-minute application session |
| POST `/api/v1/plugin-market/resolve` | Account Bearer + X-Plugin-Market-Session; pins candidate releases and dependencies |
| GET `/api/v1/plugin-market/trust-bundle?manifestDigest=...` | Same; TUF metadata and the signed target set |
| GET `/api/v1/plugin-market/policy` | Same; runtime policy |
| POST `/api/v1/plugin-market/download-authorizations` | Same + `{digest}`; short-lived download permit |
| GET `/api/v1/plugin-market/artifacts/{digest}` | Same + X-Plugin-Download-Token; controlled byte download |

Do not use the old `/trust/{roleMetadata}`, `/plugins/{id}/releases`, `/publishers` or `/channels` as current interfaces. Download, signature verification, plan digest confirmation and local transactions are handled by the unified manager; authors should not assemble production install records themselves.
