# OpenMS

This directory contains Dockerfiles for **OpenMS**, a C++ library and collection of command-line tools for mass spectrometry (MS/MS) data analysis.

## What is OpenMS?

**OpenMS** (https://www.openms.org/) provides libraries and around 150 TOPP command-line tools (for example `FileConverter`, `PeptideIndexer`, `FeatureFinderCentroided`, `OpenSwathWorkflow`, `OpenMSInfo`) for processing, analysing and quantifying proteomics and metabolomics data. Upstream: https://github.com/OpenMS/OpenMS

## Available images

Docker Hub repository: https://hub.docker.com/repository/docker/dnalinux/openms/general

- **`dnalinux/openms:latest`** — currently points to `3.6.0`
- **`dnalinux/openms:3.6.0`** — OpenMS **3.6.0** installed from the bioconda `openms=3.6.0` package with conda on `condaforge/miniforge3:latest`. Multi-arch (`linux/amd64`, `linux/arm64`).
- **`dnalinux/openms:2.2.0`** — the older OpenMS 2.2.0 image built from the Roestlab release archive on `biocontainers/biocontainers:v1.0.0_cv4`. `linux/amd64` only.

## Building the image

The image is already published on Docker Hub; pull the tag you need from the repository listed under **Available images**. To build it yourself instead, use any local tag you like — the `dnalinux/` prefix is only used by the project maintainers when publishing.

```bash
cd 3.6.0
docker build -t openms:3.6.0 .
```

## Smoke test

```bash
docker run -it --rm dnalinux/openms:3.6.0 OpenMSInfo
docker run -it --rm dnalinux/openms:3.6.0 FileConverter --help
```

## License

OpenMS is released under the three-clause BSD license (SPDX: BSD-3-Clause). The Dockerfile records `about.license="BSD-3-Clause"`.
