# NGINX: ReadyStack build kit

The offline build kit for the Docker image `readystack/nginx:1.31.10-CE-ubuntu24.04-r1`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [1.31.10-CE-ubuntu24.04-r1](https://github.com/readystack-dev/nginx/releases/tag/1.31.10-CE-ubuntu24.04-r1)
- Image: [`docker.io/readystack/nginx:1.31.10-CE-ubuntu24.04-r1`](https://hub.docker.com/r/readystack/nginx/tags), manifest digest `sha256:750c231bf3d56a9fc7c90fa7e184d7d05a806809c3abcaf16f4c93a16bea959b`
- Product page: https://readystack.dev/products/nginx
- Source and build recipe: https://readystack.dev/products/nginx/recipe
- Build trail: https://readystack.dev/products/nginx/trail/1.31.10-CE-ubuntu24.04-r1
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=nginx

## The image

Single container. The nginx master process is the container's main process (ENTRYPOINT /opt/nginx/sbin/nginx with the default arguments `-g 'daemon off;'`) and starts the worker processes. nginx is compiled from source by this image's build (./auto/configure, make, make install). No database, no sidecar and no state kept on disk: with no mounts at all, the shipped configuration (/etc/nginx/nginx.conf and /etc/nginx/conf.d/default.conf) serves upstream's welcome page and other static files from /usr/share/nginx/html on port 8080. Beyond that, what the server does is decided by the configuration you mount; it works as a web server, a reverse proxy, a TCP/UDP (stream) proxy and a mail proxy.

## Who uses NGINX and why

Web developers and system administrators who serve websites and put applications behind a reverse proxy.

NGINX is an HTTP web server, reverse proxy, content cache and load balancer, and can also proxy TCP, UDP and mail traffic.

A typical use: A team serves a web application's pages and its API from the same address. NGINX serves the static files directly, terminates TLS, caches responses, and passes API requests to a pool of application servers with load balancing.

From the upstream project's own description: https://github.com/nginx/nginx, https://nginx.org/en/.

## This release

- Docker Scout policy grade at release: **A** (94%), graded 2026-11-24 with `docker scout policy` (CLI 1.26.0, docker-default configuration).
  - Docker Scout counts 9 packages with copyleft licences (GPL, LGPL, MPL), all of them operating-system packages (it counts only packages whose licence it can read; the SBOM lists every component).
- Signed with ReadyStack's release key (fingerprint `04daa92344a52dbc`): https://readystack.dev/keys/cosign.pub.
- Runs as a non-root user (`nginx`).
- Attestations on the image: an SPDX SBOM and SLSA provenance v1.
- Rebuilt from this kit with network egress blocked on 2026-11-24; the rebuilt image digest is the published one.
- Base: Ubuntu 24.04.

The current grade, measured again every day, is on https://readystack.dev/products/nginx.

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

— ReadyStack · https://readystack.dev
