# Dockerfile
# OmicsContainers layout: <software>/<version>/Dockerfile
# Workflow: Full Single-Cell RNA-seq Pipeline (single-cell-atlas)
# Content: R (Seurat, Monocle3, CellChat) + Python (Scanpy, scVI, CellTypist)

# rocker/r-ver: fixed R version, Posit Package Manager (P3M) as CRAN mirror,
# frozen CRAN snapshot on version tags -> reproducible builds.
# R 4.1.2 (Ubuntu 22.04 archive) is too old for current CRAN packages (e.g. S7/ggplot2).
FROM rocker/r-ver:4.5

LABEL base_image="rocker/r-ver:4.5" \
      software="single-cell-atlas" \
      software.version="1.0.0" \
      about.summary="Comprehensive scRNA-seq pipeline environment. Integrates R-based analysis (Seurat, Monocle3, CellChat) and Python-based analysis (Scanpy, scVI, CellTypist). Covers the full pipeline from raw counts to biological interpretation." \
      about.home="https://github.com/DNALinux/OmicsContainers" \
      about.license="Apache-2.0" \
      about.tags="field::biology:bioinformatics, single-cell, scRNA-seq, Seurat, Scanpy, R, Python" \
      maintainer="DNALinux <dnalinux@toyoko.io>"

ENV DEBIAN_FRONTEND=noninteractive

# ---- System libraries --------------------------------------------------------
# Includes dependencies for R (igraph, Seurat, Monocle3, CellChat) and Python (scVI, Scanpy)
RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential \
      gfortran \
      pkg-config \
      curl \
      wget \
      git \
      libcurl4-openssl-dev \
      libssl-dev \
      libxml2-dev \
      zlib1g-dev \
      libbz2-dev \
      liblzma-dev \
      libgl1 \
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
      libgit2-dev \
      libgdal-dev \
      libgeos-dev \
      libproj-dev \
      libudunits2-dev \
      libboost-dev \
      libzstd-dev \
      libsqlite3-dev \
      python3-dev \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# ---- R packages (binaries from Posit Package Manager on amd64) ---------------
# Bioconductor packages are source-only and compiled here.
RUN install2.r --error --skipinstalled --ncpus -1 \
      remotes \
      BiocManager \
      Seurat \
      Matrix \
      igraph \
      ggplot2 \
    && R -q -e "BiocManager::install(c('DelayedArray','HDF5Array','SingleCellExperiment','BiocGenerics','S4Vectors','BiocNeighbors','BiocParallel','SummarizedExperiment','batchelor','DelayedMatrixStats','limma'), Ncpus=4, update=FALSE, ask=FALSE)" \
    && rm -rf /tmp/downloaded_packages

# GitHub packages (Seurat master, Monocle3, CellChat)
RUN R -q -e "options(Ncpus=4); remotes::install_github(c('satijalab/seurat', 'cole-trapnell-lab/monocle3', 'sqjin/CellChat'), upgrade='never', dependencies=NA)" \
    && rm -rf /tmp/Rtmp*

# ---- Python Installation (Miniconda for isolated bio-stack) -----------------
ENV CONDA_DIR=/opt/conda
RUN wget --quiet https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda.sh && \
    /bin/bash ~/miniconda.sh -b -p $CONDA_DIR && \
    rm ~/miniconda.sh

# Isolated Python 3.11 environment. The old bioconda resolution picked
# scvi-tools 0.20 + incompatible jax/chex, so install the Python stack with pip
# (CPU-only PyTorch wheel) instead.
ENV PYTHON_ENV=$CONDA_DIR/envs/sc
ENV PATH=$PYTHON_ENV/bin:$CONDA_DIR/bin:$PATH
RUN conda create -y -c conda-forge --override-channels -p $PYTHON_ENV python=3.11 pip \
    && $PYTHON_ENV/bin/pip install --no-cache-dir torch --index-url https://download.pytorch.org/whl/cpu \
    && $PYTHON_ENV/bin/pip install --no-cache-dir \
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

# CellChat needs Bioconductor's ComplexHeatmap, which remotes does not pull in automatically
RUN R -q -e "BiocManager::install('ComplexHeatmap', Ncpus=4, update=FALSE, ask=FALSE)" \
    && R -q -e "options(Ncpus=4); remotes::install_github('sqjin/CellChat', upgrade='never', dependencies=NA)" \
    && rm -rf /tmp/Rtmp*

# ---- Validation -------------------------------------------------------------
RUN R -q -e "library(Seurat); library(Matrix); library(igraph); library(monocle3); library(CellChat); sessionInfo()" \
    && python -c "import scanpy, scvi, celltypist, decoupler, scrublet; print('Python stack verified')"

WORKDIR /data

CMD ["/bin/bash"]
