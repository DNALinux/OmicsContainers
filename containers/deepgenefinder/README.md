# DeepGeneFinder

This directory contains the GPU-enabled Docker packaging for **DeepGeneFinder**, a
deep-learning gene prediction tool for prokaryotic genomes and metagenomes.

Upstream: https://github.com/burstein-lab/DeepGeneFinder

## What is DeepGeneFinder?

DeepGeneFinder predicts protein-coding genes in prokaryotic and metagenomic
data using a deep neural network plus a C++/CUDA/TensorRT inference engine. It
is developed by the Burstein lab.

## Available image

* **`dnalinux/deepgenefinder:0.2.4`** — DeepGeneFinder **0.2.4** built from the
  upstream `main` branch (commit `371b5061`) on top of
  `nvcr.io/nvidia/tensorrt:25.01-py3`. `linux/amd64` only; requires an NVIDIA
  GPU and the NVIDIA Container Toolkit at both build and run time.

Docker Hub repository: https://hub.docker.com/repository/docker/dnalinux/deepgenefinder

## Getting the models

Model files are **not included in the image**. Download them from the upstream
Zenodo record (DOI `10.5281/zenodo.25100477`) and place them in a local
`models/` directory so that the default checkpoint exists at
`models/genemodel/lean_cl1_edge.pt`.

## Building the image

The image is published on Docker Hub; pull the tag you need from the repository
listed above. To build it yourself instead, use any local tag you like — the
`dnalinux/` prefix is only used by the project maintainers when publishing.

```bash
cd 0.2.4
docker build -t deepgenefinder:0.2.4 .
```

Optional build arguments:

* `DGF_BUILD_JOBS` — number of parallel C++/CUDA compilation jobs (default: all
  CPUs; each job may use 1-2 GB of RAM).
* `DGF_UID` / `DGF_GID` — uid/gid of the unprivileged `dgf` user that writes
  outputs (default: 1000/1000).

## Running the container

All runtime commands need `--gpus 1` (or the equivalent for your environment)
and a mounted `models/` directory at `/models`.

### Deploy the TensorRT engine

Engines are GPU-architecture and TensorRT-version specific, so they must be
built once for the target GPU. The `deploy-engine` entrypoint target deploys and
caches the engine in `/engines` (use a volume so it persists between runs):

```bash
docker run --rm --gpus 1 \
    -v "$PWD/models:/models:ro" \
    -v dgf-engines:/engines \
    dnalinux/deepgenefinder:0.2.4 deploy-engine
```

### Run gene prediction

Mount your input FASTA under `/data` and run the `predict` command:

```bash
docker run --rm --gpus 1 \
    -v "$PWD/models:/models:ro" \
    -v "$PWD/data:/data" \
    dnalinux/deepgenefinder:0.2.4 \
    predict /data/genome.fasta \
    --ckpt /models/genemodel/lean_cl1_edge.pt \
    -o /data/out
```

### Run the low-level `dgf_infer` CLI

```bash
docker run --rm --gpus 1 \
    -v "$PWD/models:/models:ro" \
    -v dgf-engines:/engines \
    -v "$PWD/data:/data" \
    dnalinux/deepgenefinder:0.2.4 \
    dgf_infer --help
```

### Interactive shell

```bash
docker run --rm --gpus 1 -it \
    -v "$PWD/models:/models:ro" \
    -v dgf-engines:/engines \
    -v "$PWD/data:/data" \
    dnalinux/deepgenefinder:0.2.4 bash
```

## Runtime environment variables

* `DGF_CKPT` — checkpoint path inside the container (default: `/models/genemodel/lean_cl1_edge.pt`).
* `DGF_ENGINE_ROOT` — where deployed engines are cached (default: `/engines`).
* `DGF_DEVICE` — CUDA device index for deployment/inference (default: `0`).
* `DGF_PRECISION` — engine precision for deployment (default: `fp16`).
* `DGF_REDEPLOY=1` — force re-deployment even if a cached engine exists.

## License

DeepGeneFinder is released under the GPL-3.0-or-later license. See the upstream
repository for the full license text.
