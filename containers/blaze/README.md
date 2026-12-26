# BLAZE

This directory contains Dockerfiles for **BLAZE**, a tool for barcode identification from long reads for analyzing single-cell gene expression.

## What is BLAZE?

**BLAZE** (https://github.com/shimlab/BLAZE/) identifies cell barcodes from long-read sequencing data for single-cell gene expression analysis. Upstream: https://github.com/shimlab/BLAZE/

## Available images

Docker Hub repository: https://hub.docker.com/repository/docker/dnalinux/blaze/general

- **`dnalinux/blaze:2.6.0`** — BLAZE **2.6.0** (upstream tag `v2.6.0`) installed with `pip` from the `blaze2==2.6.0` package on `python:3.10-slim-trixie`. Multi-arch (`linux/amd64`, `linux/arm64`).

## Building the image

The image is already published on Docker Hub; pull the tag you need from the repository listed under **Available images**. To build it yourself instead, use any local tag you like — the `dnalinux/` prefix is only used by the project maintainers when publishing.

```bash
cd 2.6.0
docker build -t blaze:2.6.0 .
```

## Smoke test

```bash
docker run -it --rm dnalinux/blaze:2.6.0 blaze --help
```

## License

BLAZE is released under the GNU General Public License version 3 (GPL-3.0-only), per the upstream repository.
