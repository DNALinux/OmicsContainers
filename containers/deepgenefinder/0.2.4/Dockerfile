# DeepGeneFinder container with NVIDIA GPU support.
#
# This is an OmicsContainers packaging of DeepGeneFinder, a deep-learning gene
# prediction tool for prokaryotic genomes and metagenomes. Because the high-
# performance inference engine uses CUDA and TensorRT, the image is based on
# NVIDIA's TensorRT base image rather than the usual Debian image used by the
# rest of OmicsContainers.
#
# The model weights are NOT baked into the image: TensorRT engines are GPU
# architecture and TRT version specific. Mount the model directory at /models at
# runtime. Pre-built engines are cached in /engines (use a volume).
#
# Build requirements: a host with the NVIDIA Container Toolkit and access to
# nvcr.io. The build itself does not need a GPU (tests are disabled).
#
#   docker build -t dnalinux/deepgenefinder:0.2.4 .
#   docker run --rm --gpus 1 -v "$PWD/models:/models:ro" -v dgf-engines:/engines \
#       dnalinux/deepgenefinder:0.2.4 deploy-engine
#   docker run --rm --gpus 1 -v "$PWD/models:/models:ro" -v "$PWD/data:/data" \
#       dnalinux/deepgenefinder:0.2.4 predict /data/genome.fasta \
#       --ckpt /models/genemodel/lean_cl1_edge.pt -o /data/out
#
# Based on the upstream Dockerfile at
# https://github.com/burstein-lab/DeepGeneFinder/blob/main/Dockerfile

FROM nvcr.io/nvidia/tensorrt:25.01-py3

LABEL software="deepgenefinder" \
    base_image="nvcr.io/nvidia/tensorrt:25.01-py3" \
    container="deepgenefinder" \
    about.summary="Deep-learning gene prediction for prokaryotic genomes and metagenomes" \
    about.home="https://github.com/burstein-lab/DeepGeneFinder" \
    software.version="0.2.4" \
    upstream.version="0.2.4" \
    version="1" \
    about.copyright="Asaf Zorea, David Burstein and the DeepGeneFinder contributors" \
    about.license="GPL-3.0-or-later" \
    about.license_file="https://github.com/burstein-lab/DeepGeneFinder/blob/main/LICENSE" \
    maintainer="Sebastian Bassi <sebastian@toyoko.io>" \
    about.tags="genomics,gene-prediction,deep-learning,gpu"

ENV DEBIAN_FRONTEND=noninteractive \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

# Build tools for the C++ engine. The TensorRT base image already provides
# CUDA/nvcc, TensorRT, cuDNN and Python 3.12. Ubuntu's cmake (3.28) is newer
# than the base's own CMake, so /usr/bin/cmake is used below.
RUN apt-get update && \
    apt-get install -y --no-install-recommends git build-essential ninja-build cmake && \
    rm -rf /var/lib/apt/lists/*

# Clone the upstream source at a pinned commit for reproducibility. The model
# weights live in models/ and are intentionally excluded from the image (they are
# GPU-architecture specific after TensorRT conversion); mount them at /models at
# runtime. A partial clone + sparse checkout keeps the image free of those blobs.
ARG DGF_COMMIT=371b506106b9a0fb849e76d825250a3775036245
ARG DGF_VERSION=0.2.4
WORKDIR /app
RUN git clone --filter=blob:none --no-checkout https://github.com/burstein-lab/DeepGeneFinder.git . && \
    git sparse-checkout init --no-cone && \
    git sparse-checkout set '/*' '!/models/' && \
    git checkout "${DGF_COMMIT}"

# Install the Python package and its GPU dependencies. The lockfile matches the
# base image's CUDA 12.8 (cu128). onnx is required by the TensorRT engine
# export path; tensorrt itself comes with the base image.
RUN python3 -m pip install --upgrade pip && \
    python3 -m pip install -r requirements.txt -e ".[gpu]" "onnx>=1.16" pybind11

# Build the C++/CUDA/TensorRT engine (pybind11 module dgf_cpp + dgf_infer CLI).
# Tests are disabled because no GPU is available during `docker build`.
# DGF_MARCH_NATIVE=OFF keeps the host code portable across x86-64 CPUs.
# DGF_BUILD_JOBS limits parallel compilation (each CUDA job may use 1-2 GB).
ARG DGF_BUILD_JOBS=
RUN PYBIND11_DIR="$(python3 -c 'import pybind11; print(pybind11.get_cmake_dir())')" && \
    /usr/bin/cmake -S gene_finder_cpp -B gene_finder_cpp/build -G Ninja \
        -DCMAKE_BUILD_TYPE=Release \
        -Dpybind11_DIR="$PYBIND11_DIR" \
        -DDGF_BUILD_PYTHON=ON -DDGF_BUILD_CLI=ON -DDGF_BUILD_TESTS=OFF \
        -DDGF_WITH_OPENMP=ON -DDGF_MARCH_NATIVE=OFF -DDGF_CUDA_ARCH="70;75;80;86;89;90" && \
    /usr/bin/cmake --build gene_finder_cpp/build -j"${DGF_BUILD_JOBS:-$(nproc)}"

# Make the built dgf_cpp module and dgf_infer CLI importable/runnable.
ENV PYTHONPATH=/app/gene_finder_cpp/build:/app \
    PATH=/app/gene_finder_cpp/build:$PATH

RUN chmod +x docker/entrypoint.sh

# Run as an unprivileged user `dgf` (uid 1000 / gid 1000 by default). Pass
# --build-arg DGF_UID=<uid> (and DGF_GID=<gid>) to match another host owner.
ARG DGF_UID=1000
ARG DGF_GID=
RUN (userdel --remove ubuntu 2>/dev/null || true) && \
    groupadd --non-unique --gid "${DGF_GID:-$DGF_UID}" dgf && \
    useradd --create-home --non-unique --uid "${DGF_UID}" --gid dgf --shell /usr/sbin/nologin dgf && \
    mkdir -p /engines && chown -R dgf:dgf /home/dgf /engines
ENV HOME=/home/dgf \
    DGF_ENGINE_ROOT=/engines
USER dgf

VOLUME ["/models", "/engines"]

# Entrypoint supports: deploy-engine, dgf_infer ..., bash/sh, or any
# gene-finder command (e.g. predict ...). No arguments prints usage.
ENTRYPOINT ["/app/docker/entrypoint.sh"]
