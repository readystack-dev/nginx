# Provenance — NGINX (`1.31.10-CE-ubuntu24.04-r2`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/nginx/nginx
- Revision built: `release-1.31.10` (commit `6c42faed5ed3b296074dfe59dea3d9312118702f`)
- Source tree: `30b1e300a9859801916b2aef8707f40ed7d489117582f461334f09b10c4b9190` over 544 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-c`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796194197` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/nginx:1.31.10-CE-ubuntu24.04-r2` — index digest `sha256:a6df38ba369831b7114fcb440027c649f00dd81c42c1e0e22eb4b42b404d488c` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:b70c30b6e4408c84bc1459b11d2a9295aa10cdd71a29b2b43b9bd299179e6c96` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/nginx:1.31.10-CE-ubuntu24.04-r2`

## Pinned inputs, and why

- 22 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 2, pins in the kit's dockerfiles 5, readystack's build engine 6, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-nginx-1.31.10-CE-ubuntu24.04-r2.trail.json`, published beside this archive and signed with the release key (`ReadyStack-nginx-1.31.10-CE-ubuntu24.04-r2.trail.json.sigstore`), and readable at https://readystack.dev/products/nginx/trail/1.31.10-CE-ubuntu24.04-r2.

