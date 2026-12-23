# syntax=docker/dockerfile:1

# BioFigure 3.9.4: scientific figure design skill for coding assistants, with
# editable R/Python code for biological and multi-omics data.
#
# Upstream is an agent skill (SKILL.md + scripts + atlas + examples), not an
# installable application. The image carries the complete biofigure/ folder at
# /opt/biofigure plus the runtime the skill checks for:
#
#   - R 4.6.1 (conda-forge) with every package in the portable-profile version
#     lock (biofigure/static/core/public-runtime-versions.tsv) compiled from
#     CRAN/Bioconductor source into /opt/biofigure/R-library, including
#     ComplexHeatmap 2.28.0 from Bioconductor 3.23 and the helper packages it
#     imports. conda-forge has no R 4.6.1 rebuilds of these R packages and the
#     pinned versions stop at R 4.5, so the upstream installer builds them.
#   - Python 3 (Debian) in a virtual environment with the pinned PyYAML and
#     Pillow plus matplotlib (requirements-python.txt)
#   - Arial fonts (Microsoft core fonts arial32.exe, checksum-verified and
#     extracted with cabextract), Ghostscript 10 and Poppler for the PDF
#     export and inspection paths
#
# The upstream skill checks these exact versions and fonts:
#
#   Rscript /opt/biofigure/scripts/install_public_dependencies.R \
#       --check --profile portable
#
# returns READY only when R is exactly 4.6.1, all locked packages match,
# Arial is present, Ghostscript is available and the required tools are found.
#
# The `portable` profile covers the seven synthetic examples and OncoPrint.
# The optional `all-public` profile (extra specialist Bioconductor packages,
# pinned HiCExperiment/HiContacts sources) is not preinstalled; install it into
# a mounted library with:
#
#   docker run --rm -v "$PWD":/ftmp -w /ftmp dnalinux/biofigure:3.9.4-src \
#       Rscript /opt/biofigure/scripts/install_public_dependencies.R \
#       --install --library /ftmp/R-library --profile all-public
# and point R_LIBS_USER at both libraries when rendering:
#
#   -e R_LIBS_USER=/ftmp/R-library:/opt/biofigure/R-library
#
# The skill tree is pinned to upstream tag v3.9.4 (commit f953d719e7c1).
#
#   docker run --rm -v $(pwd):/ftmp -w /ftmp dnalinux/biofigure:3.9.4-src \
#       biofigure --version
#   docker run --rm -v $(pwd):/ftmp -w /ftmp dnalinux/biofigure:3.9.4-src \
#       python3 /opt/biofigure/scripts/run_public_example.py boxplot \
#       --output-dir work/boxplot --formats png

# ---- Stage 1: fetch the skill at the release tag and the Arial fonts ----
FROM debian:trixie-slim AS source

ARG BIOFIGURE_COMMIT=f953d719e7c1f549e50cb4ca55693a5c944d1ac4
ARG ARIAL32_SHA256=85297a4d146e9c87ac6f74822734bdee5f4b2a722d7eaa584b7f2cbf76f478f6

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        cabextract \
        curl \
        git \
    && rm -rf /var/lib/apt/lists/*

# Only biofigure/ is needed to run the skill; the upstream website/gallery
# assets (hundreds of MB) are not part of the image.
WORKDIR /src
RUN git clone --filter=blob:none --no-checkout --depth 1 --branch v3.9.4 \
        https://github.com/Woyekun-cell/BioFigure.git . && \
    git sparse-checkout init --cone && \
    git sparse-checkout set biofigure && \
    git checkout && \
    test "$(git rev-parse HEAD)" = "${BIOFIGURE_COMMIT}" && \
    test -f biofigure/SKILL.md

# Arial is required by the skill's font gate. The Microsoft core fonts
# arial32.exe package is freely redistributable; extract only the TTF files.
RUN curl -fsSL -o /tmp/arial32.exe https://downloads.sourceforge.net/corefonts/arial32.exe && \
    echo "${ARIAL32_SHA256}  /tmp/arial32.exe" | sha256sum -c - && \
    mkdir -p /fonts && \
    cabextract -q -d /fonts /tmp/arial32.exe && \
    rm -f /tmp/arial32.exe /fonts/FONTINST.EXE /fonts/fontinst.inf && \
    ls /fonts/Arial*.TTF

# ---- Stage 2: R 4.6.1 environment with the pinned packages ----
FROM debian:trixie-slim AS conda-env

ARG R_VERSION=4.6.1

ENV DEBIAN_FRONTEND=noninteractive \
    MAKEFLAGS=-j4 \
    R_LIBS_USER=/opt/biofigure/R-library \
    PKG_CONFIG_PATH=/opt/miniconda3/envs/biofigure/lib/pkgconfig \
    PATH="/opt/miniconda3/envs/biofigure/bin:${PATH}"

# Build tools and development libraries needed to compile the locked R
# packages from source (ragg/systemfonts need freetype/fontconfig/png/harfbuzz;
# stringi uses ICU; ape/digest/jsonlite/yaml/IRanges use C/Fortran).
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        build-essential \
        ca-certificates \
        curl \
        fontconfig \
        gfortran \
        libbz2-dev \
        libcurl4-openssl-dev \
        libfontconfig1-dev \
        libfreetype-dev \
        libfribidi-dev \
        libharfbuzz-dev \
        libicu-dev \
        libjpeg-dev \
        liblzma-dev \
        libpng-dev \
        libssl-dev \
        libtiff-dev \
        libwebp-dev \
        libxml2-dev \
        pkg-config \
        zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

RUN if [ $(uname -m) = x86_64 ] ; then arch=x86_64; \
    elif [ $(uname -m) = aarch64 ] ; then arch=aarch64; \
    else echo "Architecture $(uname -m) is not supported" >&2; exit 1; \
    fi && \
    curl -fsSL https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-${arch}.sh \
        -o /tmp/miniconda.sh && \
    bash /tmp/miniconda.sh -b -p /opt/miniconda3 && \
    rm -f /tmp/miniconda.sh

RUN /opt/miniconda3/bin/conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main && \
    /opt/miniconda3/bin/conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r && \
    /opt/miniconda3/bin/conda config --remove channels defaults || true && \
    /opt/miniconda3/bin/conda config --add channels conda-forge && \
    /opt/miniconda3/bin/conda install --yes --quiet mamba && \
    /opt/miniconda3/bin/mamba create --yes -n biofigure \
        r-base=${R_VERSION} \
        c-compiler \
        cxx-compiler \
        fortran-compiler \
        zlib \
        libpng \
        libjpeg-turbo \
        libtiff \
        libwebp \
        freetype \
        fontconfig \
        harfbuzz \
        fribidi \
        icu \
        pkg-config \
        libxml2 \
        libcurl \
        openssl && \
    /opt/miniconda3/bin/conda clean --all --yes && \
    /opt/miniconda3/bin/mamba clean --all --yes && \
    /opt/miniconda3/bin/conda list -n biofigure | grep -E "^r-base +${R_VERSION} " && \
    /opt/miniconda3/envs/biofigure/bin/Rscript -e \
        'stopifnot(as.character(getRversion()) == "4.6.1")'

# The upstream installer builds every package in the version lock from its
# official CRAN/Bioconductor source into a dedicated library. conda-forge has
# no R 4.6.1 rebuilds of its R packages, so the CRAN dependency closure is
# installed from source first (the installer's archived-tarball path does not
# resolve dependencies), in the same library so the installer can then build
# the exact locked versions over it. Fonts and the skill tree are copied here
# so the installer's own post-install check runs and must report READY.
COPY --from=source /fonts /usr/share/fonts/truetype/msttcorefonts
COPY --from=source /src/biofigure /opt/biofigure
RUN mkdir -p /root/.R && \
    printf 'CPPFLAGS += -I/opt/miniconda3/envs/biofigure/include -I/opt/miniconda3/envs/biofigure/include/freetype2\nLDFLAGS += -L/opt/miniconda3/envs/biofigure/lib\n' > /root/.R/Makevars && \
    fc-cache -f && \
    /opt/miniconda3/envs/biofigure/bin/Rscript -e \
        'options(Ncpus = 4); lib <- "/opt/biofigure/R-library"; \
         dir.create(lib, recursive = TRUE, showWarnings = FALSE); \
         repos <- c(CRAN = "https://cloud.r-project.org"); \
         ap <- available.packages(repos = repos, type = "source"); \
         locked <- c("ggplot2", "ragg", "systemfonts", "jsonlite", "yaml", "digest", \
                     "circlize", "ape", "ggrepel", "scales", "stringi"); \
         manual <- c("GetoptLong", "colorspace", "clue", "RColorBrewer", \
                     "GlobalOptions", "png", "matrixStats", "foreach", \
                     "doParallel", "codetools"); \
         deps <- unique(unlist(tools::package_dependencies(locked, db = ap, \
                     recursive = TRUE, which = c("Depends", "Imports", "LinkingTo")))); \
         deps <- setdiff(union(deps, manual), locked); \
         install.packages(deps, lib = lib, repos = repos, type = "source")' && \
    /opt/miniconda3/envs/biofigure/bin/Rscript -e \
        'lib <- "/opt/biofigure/R-library"; \
         install.packages(c("https://cloud.r-project.org/src/contrib/scales_1.4.0.tar.gz", \
                            "https://cloud.r-project.org/src/contrib/Archive/systemfonts/systemfonts_1.3.2.tar.gz", \
                            "https://cloud.r-project.org/src/contrib/Archive/textshaping/textshaping_1.0.5.tar.gz"), \
                          lib = lib, repos = NULL, type = "source")'

RUN export LANG=C.UTF-8 LC_ALL=C.UTF-8 && \
    /opt/miniconda3/envs/biofigure/bin/Rscript -e \
        'lib <- "/opt/biofigure/R-library"; .libPaths(c(lib, .libPaths())); \
         options(repos = c(CRAN = "https://cloud.r-project.org")); \
         if (!requireNamespace("BiocManager", quietly = TRUE)) \
             install.packages("BiocManager", lib = lib, repos = "https://cloud.r-project.org"); \
         BiocManager::install(version = "3.23", lib = lib, ask = FALSE, update = FALSE)' && \
    /opt/miniconda3/envs/biofigure/bin/Rscript \
        /opt/biofigure/scripts/install_public_dependencies.R \
        --install --library /opt/biofigure/R-library \
        --profile portable --formats png && \
    /opt/miniconda3/envs/biofigure/bin/Rscript -e \
        'stopifnot(as.character(getRversion()) == "4.6.1", \
                  as.character(packageVersion("ComplexHeatmap")) == "2.28.0", \
                  as.character(packageVersion("IRanges")) == "2.46.0")'

# ---- Stage 3: Python virtual environment for the skill scripts ----
FROM debian:trixie-slim AS python-env

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        python3 \
        python3-venv \
    && rm -rf /var/lib/apt/lists/*

RUN python3 -m venv /opt/biofigure-venv && \
    /opt/biofigure-venv/bin/pip install --no-cache-dir --upgrade pip && \
    /opt/biofigure-venv/bin/pip install --no-cache-dir \
        "PyYAML==6.0.3" \
        "Pillow==12.3.0" \
        "matplotlib>=3.9,<4" && \
    /opt/biofigure-venv/bin/python -c "import yaml, PIL, matplotlib; print('python deps OK')"

# ---- Stage 4: runtime ----
FROM debian:trixie-slim

ARG BIOFIGURE_VERSION=3.9.4
ARG BIOFIGURE_COMMIT=f953d719e7c1f549e50cb4ca55693a5c944d1ac4

LABEL software="biofigure" \
    base_image="debian:trixie-slim" \
    container="biofigure" \
    about.summary="Scientific figure design skill for coding assistants, with editable R/Python code for biological and multi-omics data" \
    about.home="https://github.com/Woyekun-cell/BioFigure" \
    software.version="3.9.4-src" \
    upstream.version="3.9.4" \
    version="1" \
    about.copyright="BioFigure contributors" \
    about.license="MIT" \
    about.license_file="https://github.com/Woyekun-cell/BioFigure/blob/main/LICENSE" \
    maintainer="Sebastian Bassi <sebastian@toyoko.io>" \
    about.tags="visualization,figures,scientific-figures,r,python,multi-omics,agent-skill"

ENV DEBIAN_FRONTEND=noninteractive \
    HOME=/ftmp \
    BIOFIGURE_UPDATE_CHECK=off \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8 \
    R_LIBS_USER=/opt/biofigure/R-library \
    PATH="/opt/biofigure-venv/bin:/opt/miniconda3/envs/biofigure/bin:${PATH}"

# Ghostscript and Poppler are required for PDF export/inspection; fontconfig
# and the font libraries let R's systemfonts see the installed Arial family.
# The remaining library packages are the runtime links of the R packages that
# were compiled against the Debian development libraries in the builder stage.
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        fontconfig \
        ghostscript \
        libbz2-1.0 \
        libcurl4t64 \
        libfontconfig1 \
        libfreetype6 \
        libfribidi0 \
        libgomp1 \
        libharfbuzz0b \
        libicu76 \
        libjpeg62-turbo \
        liblzma5 \
        libpng16-16t64 \
        libssl3t64 \
        libtiff6 \
        libwebp7 \
        libxml2 \
        poppler-utils \
        python3 \
        zlib1g \
    && rm -rf /var/lib/apt/lists/*

COPY --from=source /fonts /usr/share/fonts/truetype/msttcorefonts
RUN fc-cache -f

# Only the conda environment, the compiled R library and the Python venv are
# copied; the Miniconda base, package caches and build tools stay in the
# builder stages.
COPY --from=conda-env /opt/miniconda3/envs/biofigure /opt/miniconda3/envs/biofigure
COPY --from=conda-env /opt/biofigure/R-library /opt/biofigure/R-library
COPY --from=python-env /opt/biofigure-venv /opt/biofigure-venv

# The skill tree: SKILL.md, bin/, scripts/, references/, atlas/, examples/,
# static/, schemas/, web/ and the rest of the upstream biofigure/ folder.
COPY --from=source /src/biofigure /opt/biofigure
RUN chmod +x /opt/biofigure/bin/biofigure /opt/biofigure/bin/gallery-local && \
    ln -sf /opt/biofigure/bin/biofigure /usr/local/bin/biofigure

WORKDIR /ftmp

CMD ["biofigure"]
