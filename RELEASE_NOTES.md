# NGINX 1.31.10 — ReadyStack release `1.31.10-CE-ubuntu24.04-r2`

Generated 2026-12-02 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/nginx:1.31.10-CE-ubuntu24.04-r2` (linux/amd64). Index digest `sha256:a6df38ba369831b7114fcb440027c649f00dd81c42c1e0e22eb4b42b404d488c` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:b70c30b6e4408c84bc1459b11d2a9295aa10cdd71a29b2b43b9bd299179e6c96` [`TARGET_DIGEST.txt`].
- **Upstream:** NGINX 1.31.10 built from source at `release-1.31.10` of https://github.com/nginx/nginx — upstream notes: https://github.com/nginx/nginx/releases/tag/release-1.31.10 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `nginx`.
- **Build:** `source-rebuild-c`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `1.31.10-CE-ubuntu24.04-r1`.

## What changed in this release

- Upstream version unchanged (1.31.10); ReadyStack rebuild.
- NGINX 1.31.10 is unchanged from the release this supersedes (1.31.10-CE-ubuntu24.04-r1); this release rebuilds it. Changes: the image is rebuilt on the current ubuntu:24.04 image (sha256:261d8cb462e9…), which its maintainers updated after 1.31.10-CE-ubuntu24.04-r1 was built on sha256:9c7f200c07e3…. Settings and ports are those of 1.31.10-CE-ubuntu24.04-r1. The image keeps no data and uses no volumes: remove the old container and run this image with the same settings.

## Security status at release (measured 2026-12-02)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `nginx` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/nginx:1.31.10-CE-ubuntu24.04-r2` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** The shipped configuration has no TLS: add your own certificate (listen 8443 ssl) or keep the port on a trusted network.
- **Before exposing this service:** server_tokens is off, so the Server header and error pages do not show the nginx version; `nginx -v` inside the container still prints it.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:b70c30b6e4408c84bc1459b11d2a9295aa10cdd71a29b2b43b9bd299179e6c96`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 3 of 3 use cases passed (3 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /` (200), `GET /healthz` (200), `GET /50x.html` (200); the suite checks nothing else.

## Known issues

- None recorded.

## Defects fixed

- 29 problems found before release and fixed before it shipped (29 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/nginx:1.31.10-CE-ubuntu24.04-r2
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

