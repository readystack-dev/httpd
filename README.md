[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fhttpd-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/httpd) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/httpd)](https://hub.docker.com/r/readystack/httpd)

# Apache httpd: ReadyStack build kit

The offline build kit for the Docker image `readystack/httpd:2.4.71-CE-ubuntu24.04-r10`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [2.4.71-CE-ubuntu24.04-r10](https://github.com/readystack-dev/httpd/releases/tag/2.4.71-CE-ubuntu24.04-r10)
- Image: [`docker.io/readystack/httpd:2.4.71-CE-ubuntu24.04-r10`](https://hub.docker.com/r/readystack/httpd/tags), manifest digest `sha256:5c114807f87281a1fa393c577e65d708ffe8f8075442f109884709b1b9956fba`
- Product page: https://readystack.dev/products/httpd
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=httpd

## The image

Single container, Apache httpd compiled from source: the event MPM's parent process in the foreground as PID 1 with its worker processes, all as the non-root user httpd. Serves files from /opt/httpd/htdocs and, with the modules you load, proxies to backends. No database, no sidecar, no state of its own.

Apache httpd is distributed under its upstream licence (Apache-2.0); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [2.4.71-CE-ubuntu24.04-r10 release](https://github.com/readystack-dev/httpd/releases/tag/2.4.71-CE-ubuntu24.04-r10): `ReadyStack-httpd-2.4.71-CE-ubuntu24.04-r10.tar.gz` (563.3 MB), SHA-256 `bd7d434abe30deab110d01c323a7f4ad716a32c9fca2414a0696abdab6c0e3a0`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-httpd-2.4.71-CE-ubuntu24.04-r10.rebuild.json.sigstore ReadyStack-httpd-2.4.71-CE-ubuntu24.04-r10.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-httpd-2.4.71-CE-ubuntu24.04-r10.tar.gz
cd 2.4.71-CE-ubuntu24.04-r10
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-httpd-2.4.71-CE-ubuntu24.04-r10.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/httpd/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
