# Dockerfile
# OmicsContainers layout: <software>/<version>/Dockerfile
# Workflow: Full Single-Cell RNA-seq Pipeline (single-cell-atlas)
# Content: R (Seurat, Monocle3, CellChat) + Python (Scanpy, scVI, CellTypist)

FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive

LABEL base_image="ubuntu:22.04" \
      software="single-cell-atlas" \
      software.version="1.0.0" \
      about.summary="Comprehensive scRNA-seq pipeline environment. Integrates R-based analysis (Seurat, Monocle3, CellChat) and Python-based analysis (Scanpy, scVI, CellTypist). Covers the full pipeline from raw counts to biological interpretation." \
      about.home="https://github.com/DNALinux/OmicsContainers" \
      about.license="Apache-2.0" \
      about.tags="field::biology:bioinformatics, single-cell, scRNA-seq, Seurat, Scanpy, R, Python" \
      maintainer="DNALinux <dnalinux@toyoko.io>"

# ---- System libraries --------------------------------------------------------
# Includes dependencies for R (igraph, Seurat) and Python (scVI, Scanpy)
RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
      curl \
      wget \
      git \
      libcurl4-openssl-dev \
      libssl-dev \
      libxml2-dev \
      zlib1g-dev \
      libbz2-dev \
      liblzma-dev \
      libgl1-mesa-glx \
      libglpk-dev \
      libgmp-dev \
      libfontconfig1-dev \
      libharfbuzz-dev \
      libfribidi-dev \
      libfreetype6-dev \
      libpng-dev \
      libtiff5-dev \
      libjpeg-dev \
      libhdf5-dev \
      && rm -rf /var/lib/apt/lists/*

# ---- R Installation (following rocker-like patterns) ------------------------
RUN apt-get update && apt-get install -y r-base=4.1.2-1ubuntu2 r-base-dev=4.1.2-1ubuntu2 && rm -rf /var/lib/apt/lists/*

# Use remotes instead of devtools for a lighter installation of GitHub packages
RUN R -e "install.packages(c('remotes', 'Matrix', 'igraph', 'ggplot2'), repos='https://cloud.r-project.org/')" \
    && R -e "remotes::install_github('satijalab/seurat')" \
    && R -e "remotes::install_github('cole-trapnell-lab/monocle3')" \
    && R -e "remotes::install_github('sqjin/CellChat')"

# ---- Python Installation (Miniconda for isolated bio-stack) -----------------
ENV CONDA_DIR /opt/conda
RUN wget --quiet https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda.sh && \
    /bin/bash ~/miniconda.sh -b -p $CONDA_DIR && \
    rm ~/miniconda.sh

ENV PATH=$CONDA_DIR/bin:$PATH

# Install Python bioinformatics stack
RUN conda install -y -c conda-forge -c bioconda \
    python=3.10 \
    scanpy \
    scvi-tools \
    celltypist \
    decoupler \
    scrublet \
    pandas \
    numpy \
    matplotlib \
    seaborn \
    && conda clean --all -y

# ---- Validation -------------------------------------------------------------
RUN R -q -e "library(Seurat); library(Matrix); library(igraph); sessionInfo()" \
    && python -c "import scanpy; import scvi; print('Python stack verified')"

WORKDIR /data

CMD ["/bin/bash"]
