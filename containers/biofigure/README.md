# biofigure

This directory contains the Dockerfile for **BioFigure**, a scientific figure design skill for coding assistants, with editable R/Python code for biological and multi-omics data.

## What is BioFigure?

BioFigure is an AI agent skill for choosing, drawing, reviewing and revising publication figures from biological data. The upstream repository is a skill, not an installable application: `biofigure/SKILL.md` carries the workflow and hard gates, `scripts/` holds the CLI and render helpers, and `atlas/`, `references/`, `examples/` and `schemas/` carry the figure catalog, examples and contracts.

- Source code and handbook: https://github.com/Woyekun-cell/BioFigure
- Skill tree used here: tag `v3.9.4`, commit `f953d719e7c1f549e50cb4ca55693a5c944d1ac4`
- Manifest version: `3.9.4`

The skill enforces exact runtime versions before it will render. The image satisfies the `portable` dependency profile, which covers the seven synthetic examples and OncoPrint:

- **R 4.6.1** from conda-forge, with every locked package from `biofigure/static/core/public-runtime-versions.tsv` compiled from CRAN/Bioconductor source into `/opt/biofigure/R-library`: ggplot2 4.0.3, ragg 1.5.2, systemfonts 1.3.2, jsonlite 2.0.0, yaml 2.3.12, digest 0.6.39, circlize 0.4.18, ape 5.8-1, ggrepel 0.9.8, scales 1.4.0, stringi 1.8.9, and ComplexHeatmap 2.28.0 from Bioconductor 3.23 (with its Bioconductor dependencies, including IRanges 2.46.0). conda-forge has no R 4.6.1 rebuilds of these R packages and the pinned versions stop at R 4.5, so the upstream installer `install_public_dependencies.R --install` builds them from source.
- **Python 3.13** (Debian) in a virtual environment at `/opt/biofigure-venv` with PyYAML 6.0.3, Pillow 12.3.0 and matplotlib (matching `requirements-python.txt`).
- **Arial fonts** (Microsoft core fonts `arial32.exe`, checksum-verified and extracted with `cabextract`), **Ghostscript 10** and **Poppler** for the PDF export and inspection paths. Fonts are not bundled by BioFigure upstream; they are installed in this image because the skill's font gate requires Arial.

The full `biofigure/` folder is at `/opt/biofigure/` and the `biofigure` launcher is on `PATH`. The container sets `LANG=C.UTF-8` (the skill's files contain UTF-8 text) and `BIOFIGURE_UPDATE_CHECK=off` (no update check is run in the offline container).

## Available images

Docker Hub repository: https://hub.docker.com/repository/docker/dnalinux/biofigure/general

- **`dnalinux/biofigure:3.9.4-src`** — BioFigure 3.9.4 at upstream tag `v3.9.4` with the R 4.6.1 / Bioconductor 3.23 portable runtime, Python venv, Arial fonts, Ghostscript and Poppler. Published to Docker Hub as a multi-arch manifest (`linux/amd64`, `linux/arm64`, digest `sha256:9305506e5d76dcd7c955ec91999f30f8c8d2cb7d41d5576039b2639168e61349`). Runs as `root`, working directory `/ftmp`; about 2 GB.

Pull the image with:

```bash
docker pull dnalinux/biofigure:3.9.4-src
```

## Building the image

From the `3.9.4-src/` directory:

```bash
cd 3.9.4-src
docker build --platform linux/amd64 -t biofigure:3.9.4-src .
```

For a multi-arch build use buildx with `--platform` and `--push`:

```bash
cd 3.9.4-src
docker buildx build --platform linux/amd64,linux/arm64 \
    -t dnalinux/biofigure:3.9.4-src --push .
```

The skill tree is fetched from the upstream git tag with a partial clone plus sparse checkout of `biofigure/` only, and the commit SHA is verified during the build. The upstream repository's website/gallery assets are not part of the image. The R compilation step takes several minutes (faster natively than under amd64 emulation).

## Verification

The image was built and tested for both `linux/amd64` and `linux/arm64` (native on Apple Silicon). The skill's own dependency gate reports `READY` on both architectures:

```bash
docker run --rm --platform linux/amd64 biofigure:3.9.4-src biofigure --version
# BioFigure 3.9.4

docker run --rm --platform linux/amd64 biofigure:3.9.4-src \
    Rscript /opt/biofigure/scripts/install_public_dependencies.R \
    --check --profile portable
# status: READY, R 4.6.1, target_font_present: true, ghostscript available: true
```

Public example renders were verified through the skill's own runner (each prints `RENDERED_PENDING_VISUAL_REVIEW` and writes a PNG, or PNG+PDF with the default formats); the boxplot output is byte-identical on both architectures:

```bash
# ggplot2 boxplot example
docker run --rm --platform linux/amd64 -v "$(pwd)":/ftmp -w /ftmp biofigure:3.9.4-src \
    python3 /opt/biofigure/scripts/run_public_example.py boxplot \
    --output-dir work/boxplot --formats png

# ComplexHeatmap example (exercises the Bioconductor 3.23 packages)
docker run --rm --platform linux/amd64 -v "$(pwd)":/ftmp -w /ftmp biofigure:3.9.4-src \
    python3 /opt/biofigure/scripts/run_public_example.py heatmap \
    --output-dir work/heatmap --formats png

# Default PNG+PDF export (exercises Ghostscript)
docker run --rm --platform linux/amd64 -v "$(pwd)":/ftmp -w /ftmp biofigure:3.9.4-src \
    python3 /opt/biofigure/scripts/run_public_example.py boxplot \
    --output-dir work/boxplot-pdf

# Figure catalog search CLI
docker run --rm --platform linux/amd64 biofigure:3.9.4-src \
    biofigure find --query "volcano plot differential expression"
```

## Using the skill

Mount the directory with your data and outputs at `/ftmp` and work there. The skill instructions are inside the image at `/opt/biofigure/SKILL.md`; an agent using the container can read them with `docker run --rm biofigure:3.9.4-src cat /opt/biofigure/SKILL.md` or copy the tree to the host:

```bash
docker run --rm biofigure:3.9.4-src \
    tar -cf - -C /opt/biofigure . | tar -xf - -C ./biofigure
```

Run the CLI or scripts from the mounted directory:

```bash
docker run --rm -v "$(pwd)":/ftmp -w /ftmp biofigure:3.9.4-src \
    biofigure --help

docker run --rm -v "$(pwd)":/ftmp -w /ftmp biofigure:3.9.4-src \
    python3 /opt/biofigure/scripts/find_figure_reference.py \
    --query "volcano plot differential expression"
```

The `all-public` profile (specialist packages and pinned HiCExperiment/HiContacts sources for the retained public cases) is not preinstalled. Install it into a mounted library and point R at both libraries when rendering:

```bash
docker run --rm -v "$(pwd)":/ftmp -w /ftmp biofigure:3.9.4-src \
    Rscript /opt/biofigure/scripts/install_public_dependencies.R \
    --install --library /ftmp/R-library --profile all-public

docker run --rm -v "$(pwd)":/ftmp -w /ftmp \
    -e R_LIBS_USER=/ftmp/R-library:/opt/biofigure/R-library \
    biofigure:3.9.4-src \
    python3 /opt/biofigure/scripts/run_public_example.py boxplot \
    --output-dir work/boxplot
```

**Note on licensing:** BioFigure is MIT-licensed. The Microsoft core fonts Arial package (`arial32.exe`) is redistributable under the Microsoft core fonts EULA; only the extracted TTF files are shipped. External R/Python packages keep their own licenses (Bioconductor and CRAN). The upstream repository's `LICENSE` and `NOTICE.md` are included in `/opt/biofigure/`.
