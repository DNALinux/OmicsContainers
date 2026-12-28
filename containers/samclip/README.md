# samclip

This directory contains a Dockerfile for **samclip**, a tool that filters SAM alignments with soft and hard clipped ends.

## What is samclip?

**samclip** removes local alignments whose ends are clipped beyond a configurable threshold (reads overlapping contig ends are kept), which helps reduce false positives in variant calling. It is a single Perl 5 script with no dependencies beyond core modules. Upstream: https://github.com/tseemann/samclip

## Available images

Docker Hub repository: https://hub.docker.com/repository/docker/dnalinux/samclip/general

- **`dnalinux/samclip:latest`** — currently points to `1.0.0`
- **`dnalinux/samclip:1.0.0`** — samclip **1.0.0**, downloaded from the upstream `v1.0.0` tag and checksum-verified on `debian:trixie-slim` with `perl`. Multi-arch (`linux/amd64`, `linux/arm64`), runs as the unprivileged user `dnalinux`, working directory `/home/dnalinux`. Built from the `1.0.0` directory.

## Building the image

The image is already published on Docker Hub; pull the tag you need from the repository listed under **Available images**. To build it yourself instead, use any local tag you like — the `dnalinux/` prefix is only used by the project maintainers when publishing.

```bash
cd 1.0.0
docker build -t samclip:1.0.0 .
```

## Smoke test

```bash
docker run --rm dnalinux/samclip:1.0.0 samclip --version
```

## Usage

```bash
docker run --rm -i -v $(pwd):/home/dnalinux dnalinux/samclip:1.0.0 \
    samclip --ref reference.fa < input.sam > output.sam
```

The `--ref` reference FASTA must have a `.fai` index (for example, created with `samtools faidx`). See `samclip --help` for all options (`--max`, `--total`, `--invert`, `--progress`, `--debug`).

## License

samclip is released under the GPL-3.0 license (Dockerfile `about.license` LABEL `GPL-3.0-only`), with the upstream license text included at `/usr/share/doc/samclip/LICENSE`.
