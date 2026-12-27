# Redundans

This directory contains Dockerfiles for **Redundans**, a pipeline that scaffolds heterozygous genome assemblies.

## What is Redundans?

**Redundans** assists the assembly of heterozygous genomes. It takes assembled contigs, sequencing libraries and/or a reference sequence as input and returns a scaffolded homozygous genome assembly. The final assembly is expected to be less fragmented and smaller than the input contigs, and Redundans also closes the gaps left by genome assembly or scaffolding.

Upstream repository: https://github.com/Gabaldonlab/redundans

## Available images

Docker Hub repository: https://hub.docker.com/repository/docker/dnalinux/redundans/general

- **`dnalinux/redundans:latest`** — points to `2.01`
- **`dnalinux/redundans:2.01`** — Redundans **2.01** installed from the bioconda `redundans=2.01` package on `condaforge/miniforge3:latest`, with the pipeline dependencies (minimap2, miniasm, gfastats, meryl, bwa, snap-aligner, R packages, Python packages) from conda. `linux/amd64` only.
- **`dnalinux/redundans:2.0`** — Redundans 2.0 compiled from the Gabaldonlab repository on `python:3.9.1`. `linux/amd64` only.

## Building the image

The image is already published on Docker Hub; pull the tag you need from the repository listed under **Available images**. To build it yourself instead, use any local tag you like — the `dnalinux/` prefix is only used by the project maintainers when publishing.

```bash
cd 2.01
docker build -t redundans:2.01 .
```

## Smoke test

```bash
docker run -it --rm dnalinux/redundans:2.01 redundans.py --version
```

## License

Redundans is released under the GNU General Public License (the `license` field of the Dockerfile's LABEL block).
