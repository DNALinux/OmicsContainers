# syntax=docker/dockerfile:1

# protein-figure-skill: agent skill for publication-ready 3D protein structure
# figures, built on PyMOL-PUB 1.2 and the open-source PyMOL 2.5.0.
#
# The upstream repository is an agent skill, not an installable program: a
# SKILL.md with instructions, 17 rendering recipes (templates/*.yaml + .py),
# a smoke test, and two guide PDFs. It has no releases or tags, so the source
# is pinned by commit SHA and checksum-verified at build time.
#
# The skill requires PyMOL exactly 2.5.0. PyPI's pymol-open-source only has
# 3.x alphas, so PyMOL comes from conda-forge's pymol-open-source=2.5.0 and
# the environment is Python 3.11 (the newest Python that build supports).
# conda-forge publishes 2.5.0 for linux-64 only, so this image is amd64 only.
#
# PyMOL-PUB declares a dependency on PyPI's "pymol" package, which has no
# distribution files (the name is a placeholder), so PyMOL-PUB is installed
# with --no-deps and its runtime dependencies are pinned explicitly.
#
# PyMOL-PUB is GPL-3.0 (the skill's README says MIT, but the PyMOL-PUB
# repository and PyPI metadata say GPL). PyMOL open-source is BSD-3-Clause.
#
# Rendering is headless: PyMOL's pymol2 API starts and ray-traces without a
# display, using Mesa's software GL libraries. No X server or Xvfb is needed.
#
#   docker run --rm -v $(pwd):/ftmp -w /ftmp dnalinux/protein-figure-skill:a5208c1 \
#       protein-figure smoke-test 1AY7.pdb
#   docker run --rm -v $(pwd):/ftmp -w /ftmp dnalinux/protein-figure-skill:a5208c1 \
#       protein-figure run my_figure.py

# ---- Stage 1: fetch the upstream skill at a pinned commit ----
FROM debian:trixie-slim AS source

ARG SKILL_COMMIT=a5208c1a4c045b3e47ab084c5a97f0fa1386e341
ARG SKILL_SHA256=e40c9807fcb58ab1657e587cc94190e79fa859af2d54c7850e85e4aa580b4be8

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /src
RUN curl -fsSL -o skill.tar.gz \
        "https://github.com/WUWeifeng710/protein-figure-skill/archive/${SKILL_COMMIT}.tar.gz" && \
    echo "${SKILL_SHA256}  skill.tar.gz" | sha256sum -c - && \
    tar -xzf skill.tar.gz --strip-components=1 && \
    rm -f skill.tar.gz

# ---- Stage 2: build the Python environment with PyMOL 2.5.0 + PyMOL-PUB 1.2 ----
FROM debian:trixie-slim AS conda-env

ARG PYMOL_PUB_VERSION=1.2
ARG PYMOL_VERSION=2.5.0

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        wget \
    && rm -rf /var/lib/apt/lists/*

# Miniconda, then a conda-forge-only environment with PyMOL 2.5.0.
RUN if [ $(uname -m) = x86_64 ] ; then arch=x86_64; \
    elif [ $(uname -m) = aarch64 ] ; then arch=aarch64; \
    else echo "Architecture $(uname -m) is not supported" >&2; exit 1; \
    fi && \
    wget -q https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-${arch}.sh \
        -O /tmp/miniconda.sh && \
    bash /tmp/miniconda.sh -b -p /opt/miniconda3 && \
    rm -f /tmp/miniconda.sh

RUN /opt/miniconda3/bin/conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main && \
    /opt/miniconda3/bin/conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r && \
    /opt/miniconda3/bin/conda config --remove channels defaults || true && \
    /opt/miniconda3/bin/conda config --add channels conda-forge && \
    /opt/miniconda3/bin/conda install --yes --quiet mamba && \
    /opt/miniconda3/bin/mamba create --yes -n protein-figure \
        python=3.11 \
        pymol-open-source=${PYMOL_VERSION} \
        "numpy<2" && \
    /opt/miniconda3/bin/conda clean --all --yes && \
    /opt/miniconda3/bin/mamba clean --all --yes && \
    rm -rf /opt/miniconda3/pkgs && \
    chmod -R a+rX /opt/miniconda3

# PyMOL-PUB without its unresolvable "pymol" requirement; its runtime
# dependencies are installed explicitly with numpy kept below 2 for PyMOL 2.5.0.
RUN /opt/miniconda3/envs/protein-figure/bin/python -m pip install --no-cache-dir \
        --no-deps "PyMOL-PUB==${PYMOL_PUB_VERSION}" && \
    /opt/miniconda3/envs/protein-figure/bin/python -m pip install --no-cache-dir \
        "numpy<2" \
        "pillow>=8.2.0" \
        "biopython>=1.78" \
        "matplotlib>=3.2.0" \
        "scipy>=1.4.1" && \
    /opt/miniconda3/bin/conda list -n protein-figure pymol-open-source | grep -E "^pymol-open-source +2\.5\.0 " && \
    /opt/miniconda3/envs/protein-figure/bin/python -c \
        "from pymol2 import PyMOL; print('pymol2 OK')" && \
    /opt/miniconda3/envs/protein-figure/bin/python -c \
        "from molpub import HighlightStructureImage; print('molpub OK')"

# ---- Stage 3: runtime with only the environment and the skill ----
FROM debian:trixie-slim

ARG SKILL_COMMIT=a5208c1a4c045b3e47ab084c5a97f0fa1386e341

LABEL software="protein-figure-skill" \
    base_image="debian:trixie-slim" \
    container="protein-figure-skill" \
    about.summary="Agent skill for publication-ready 3D protein structure figures with PyMOL-PUB and PyMOL 2.5.0" \
    about.home="https://github.com/WUWeifeng710/protein-figure-skill" \
    software.version="a5208c1" \
    upstream.version="a5208c1" \
    version="1" \
    about.copyright="protein-figure-skill contributors; PyMOL-PUB by BGI-SynBio; PyMOL by Schrodinger, LLC" \
    about.license="GPL-3.0" \
    about.license_file="https://github.com/BGI-SynBio/PyMOL-PUB/blob/main/LICENSE" \
    maintainer="Sebastian Bassi <sebastian@toyoko.io>" \
    about.tags="structural-biology,visualization,pymol,publication-figures,agent-skill"

ENV DEBIAN_FRONTEND=noninteractive \
    PATH="/opt/miniconda3/envs/protein-figure/bin:${PATH}"

# Mesa software GL libraries for PyMOL, and libgomp1 required by its shared
# libraries.
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        libgl1 \
        libgl1-mesa-dri \
        libglu1-mesa \
        libgomp1 \
    && rm -rf /var/lib/apt/lists/*

# Copy only the self-contained conda environment; the Miniconda base, package
# caches and build tools stay in the builder stage.
COPY --from=conda-env /opt/miniconda3/envs/protein-figure /opt/miniconda3/envs/protein-figure

# The skill tree: SKILL.md, templates/, smoke_test.py and guides/.
COPY --from=source /src /opt/protein-figure-skill

# Runner for the skill's scripts.
COPY protein-figure /usr/local/bin/protein-figure
RUN chmod +x /usr/local/bin/protein-figure

ENV HOME=/ftmp
WORKDIR /ftmp

CMD ["protein-figure"]
