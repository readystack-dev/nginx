# NGINX: ReadyStack build kit

The offline build kit for the Docker image `readystack/nginx:1.31.10-CE-ubuntu24.04-r1`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [1.31.10-CE-ubuntu24.04-r1](https://github.com/readystack-dev/nginx/releases/tag/1.31.10-CE-ubuntu24.04-r1)
- Image: [`docker.io/readystack/nginx:1.31.10-CE-ubuntu24.04-r1`](https://hub.docker.com/r/readystack/nginx/tags), manifest digest `sha256:750c231bf3d56a9fc7c90fa7e184d7d05a806809c3abcaf16f4c93a16bea959b`
- Product page: https://readystack.dev/products/nginx
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=nginx

NGINX is distributed under its upstream licence (BSD-2-Clause); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [1.31.10-CE-ubuntu24.04-r1 release](https://github.com/readystack-dev/nginx/releases/tag/1.31.10-CE-ubuntu24.04-r1): `ReadyStack-nginx-1.31.10-CE-ubuntu24.04-r1.tar.gz` (519.9 MB), SHA-256 `945458acdb3b18a19ea2f46b23adb4c8a6764fbfb44af6a061c411ec87c3b886`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-nginx-1.31.10-CE-ubuntu24.04-r1.rebuild.json.sigstore ReadyStack-nginx-1.31.10-CE-ubuntu24.04-r1.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-nginx-1.31.10-CE-ubuntu24.04-r1.tar.gz
cd 1.31.10-CE-ubuntu24.04-r1
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-nginx-1.31.10-CE-ubuntu24.04-r1.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/nginx/recipe. The complete kit is the release download. Each release is a tag here.
