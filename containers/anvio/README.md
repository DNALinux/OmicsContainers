# anvi'o

This directory contains Dockerfiles for **anvi'o**, an analysis and visualization platform for 'omics data.

## What is anvi'o?

**anvi'o** (https://github.com/merenlab/anvio) is an analysis and visualization platform for 'omics data. It provides a large family of `anvi-*` programs covering metagenomics, pangenomics, phylogenomics and related workflows, plus an interactive interface for exploring the results.

## Available images

Docker Hub repository: https://hub.docker.com/repository/docker/dnalinux/anvio/general

- **`dnalinux/anvio:9`** — anvi'o 9 installed with `pip` into a Miniconda environment (`anvio-9`, Python 3.10) on `debian:trixie-slim`. `linux/amd64` only. There is no `latest` tag.
- **`dnalinux/anvio:7.1`** — anvi'o 7.1 installed with `pip` into a Miniconda environment (`anvio-71py37`, Python 3.7) on `debian:bookworm-slim`. `linux/amd64` only. There is no `latest` tag.

## Building the image

The images are already published on Docker Hub; pull the tag you need from the repository listed under **Available images**. To build them yourself instead, use any local tag you like — the `dnalinux/` prefix is only used by the project maintainers when publishing.

```bash
cd 9
docker build -t anvio:9 .
```

```bash
cd 7.1
docker build -t anvio:7.1 .
```

## Smoke test

Each image sets `ENTRYPOINT ["conda", "run", "--no-capture-output", "-n", "<env>"]`, so commands run inside the anvi'o conda environment:

```bash
docker run -it --rm dnalinux/anvio:9 anvi-interactive --version
docker run -it --rm dnalinux/anvio:9 anvi-self-test --suite mini --no-interactive
docker run -it --rm dnalinux/anvio:7.1 anvi-interactive --version
```

## Notes

- For version 9, the conda environment is defined by `anvio9.yaml` (conda-forge and bioconda packages from the upstream Linux installation instructions for v9, including Python 3.10). anvi'o itself and its Python dependencies are installed from the upstream `anvio-9.tar.gz` release package.
- Version 9 is `linux/amd64` only: some of the conda dependencies (such as `vmatch`, `r-tidyverse`, `r-optparse` and `bioconductor-qvalue`) do not have `linux-aarch64` builds.
- For version 7.1, the conda environment is defined by `anvio71.yaml`; `requirements.txt` lists the Python packages installed into it. The build also installs `dendropy==5.0.1` and downloads the SqueezeMeta v1.6.3 source tree into the image.
- The published images are large (version 9 is about 6.4 GB uncompressed; version 7.1 is about 3.4 GB compressed) because they bundle the full anvi'o conda environment.

## License

anvi'o is released under the GNU General Public License version 3 (GPL-3.0), per the upstream repository.
