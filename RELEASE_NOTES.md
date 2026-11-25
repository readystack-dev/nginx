# NGINX 1.31.10 — ReadyStack release `1.31.10-CE-ubuntu24.04-r1`

Generated 2026-11-24 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/nginx:1.31.10-CE-ubuntu24.04-r1` (linux/amd64). Index digest `sha256:2a4601b2217c5518de97d0a8b93a8882024fdc26786dbf0a4dbc46f7b5a15155` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:750c231bf3d56a9fc7c90fa7e184d7d05a806809c3abcaf16f4c93a16bea959b` [`TARGET_DIGEST.txt`].
- **Upstream:** NGINX 1.31.10 built from source at `release-1.31.10` of https://github.com/nginx/nginx — upstream notes: https://github.com/nginx/nginx/releases/tag/release-1.31.10 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `nginx`.
- **Build:** `source-rebuild-c`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `1.31.9-CE-ubuntu24.04-r1`.

## What changed in this release

- Upstream version 1.31.9 → 1.31.10.
- This release moves NGINX from 1.31.9 to 1.31.10, a newer release of upstream's 1.31.x line. Upstream's release notes list what changed: https://github.com/nginx/nginx/releases/tag/release-1.31.10

## Security status at release (measured 2026-11-23)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `nginx` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/nginx:1.31.10-CE-ubuntu24.04-r1` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** The shipped configuration has no TLS: add your own certificate (listen 8443 ssl) or keep the port on a trusted network.
- **Before exposing this service:** server_tokens is off, so the Server header and error pages do not show the nginx version; `nginx -v` inside the container still prints it.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:750c231bf3d56a9fc7c90fa7e184d7d05a806809c3abcaf16f4c93a16bea959b`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 3 of 3 use cases passed (3 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /` (200), `GET /healthz` (200), `GET /50x.html` (200); the suite checks nothing else.

## Known issues

- None recorded.

## Defects fixed

- 39 problems found before release and fixed before it shipped (39 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/nginx:1.31.10-CE-ubuntu24.04-r1
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

