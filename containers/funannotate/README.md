# funannotate

This directory contains Dockerfiles for **funannotate**, a eukaryotic genome annotation pipeline.

## What is funannotate?

**funannotate** (https://github.com/nextgenusfs/funannotate) is a genome prediction, annotation and comparison pipeline, originally written for fungal genomes. It runs gene prediction from ab initio predictors or from RNA-seq/EST and protein evidence, and then annotates the predicted genes with functional domains and protein signatures.

Citation: Palmer, J.M., Stajich, J.E. (2020). *Funannotate v1.8.1: Eukaryotic genome annotation* (v1.8). Zenodo. https://doi.org/10.5281/zenodo.1134477

## Available images

Docker Hub repository: https://hub.docker.com/repository/docker/dnalinux/funannotate/general

- **`dnalinux/funannotate:latest`** — currently points to `1.9.1-src`
- **`dnalinux/funannotate:1.9.1-src`** — funannotate **1.9.1** installed from the upstream `funannotate-1.9.1.tar.gz` GitHub release (SHA256 pinned) into a self-contained conda environment built from the v1.9.1 `environment.yml`, packaged into a `debian:trixie-slim` runtime; `linux/amd64` only. Includes the upstream v1.9.1 Trinity, EVidenceModeler, PASA and table2asn build scripts and the GeneMark archive. Built from `1.9.1-src/`.
- The previous unversioned `latest` image was built from the legacy root `Dockerfile` (funannotate from the upstream repository master, old conda-pack environment on `debian:buster`).

## Dockerfiles

- **`1.9.1-src/Dockerfile`** — the current release build. The build stage creates a `/venv` conda environment from the v1.9.1 `environment.yml` (copied into `1.9.1-src/`), fetches the `funannotate-1.9.1.tar.gz` GitHub release with SHA256 verification, installs it with `pip --no-deps`, and runs the upstream v1.9.1 install scripts for bowtie2, Trinity, EVidenceModeler, PASA and table2asn. The runtime stage uses `debian:trixie-slim`, copies `/venv` to the same path, installs the runtime libraries, adds the bundled `gmes.tar.gz` GeneMark archive and sets the funannotate environment variables.
- **`Dockerfile`** — legacy unversioned build from the upstream repository `master` using `condaforge/mambaforge`, `conda-pack` and `debian:buster`. Its runtime has old pinned dependencies and its exact funannotate version depended on when the image was built.
- **`Dockerfile2`** — a database layer built on the upstream `nextgenusfs/funannotate-slim` image. Its only build step is `funannotate setup -i all --wget -b dikarya microsporidia embryophyta metazoa arthropoda vertebrata protists tetrapoda`, which downloads the annotation datasets into `/opt/databases` (the `FUNANNOTATE_DB` path set by `Dockerfile`).

Docker Hub also holds separate repositories for images that bundle those datasets — `dnalinux/funannotate-dikarya`, `dnalinux/funannotate-gmes`, `dnalinux/funannotate-dikarya-gmes` and `dnalinux/funannotate-gmes-ascomycota`. Each has a single `latest` tag (`linux/amd64` only) and there is no Dockerfile for them in this repository.

## Building the image

The image is already published on Docker Hub; pull the tag you need from the repository listed under **Available images**. To build it yourself instead, use any local tag you like — the `dnalinux/` prefix is only used by the project maintainers when publishing.

```bash
cd 1.9.1-src
docker build -t funannotate:1.9.1-src .
```

The database layer has no published tag. It is built explicitly, as `Dockerfile` is the default build file, and tagged locally:

```bash
cd funannotate
docker build -f Dockerfile2 -t funannotate-db:local .
```

## Smoke test

```bash
docker run -it --rm dnalinux/funannotate:1.9.1-src funannotate --version
```

## License

funannotate is released under the BSD 2-Clause license (upstream repository `LICENSE.md`). The `1.9.1-src` Dockerfile records `about.license="BSD-2-Clause"`.
