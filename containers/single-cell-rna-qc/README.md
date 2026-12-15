# single-cell-rna-qc

Docker image for single-cell RNA-seq quality control following scverse best practices.

## What is single-cell-rna-qc?

This container packages the QC workflow from the Anthropic knowledge-work-plugins skill [`single-cell-rna-qc`](https://github.com/anthropics/knowledge-work-plugins/tree/main/bio-research/skills/single-cell-rna-qc). It performs:

- Calculation of QC metrics (total counts, gene detection, mitochondrial / ribosomal / hemoglobin content)
- MAD-based outlier filtering
- Hard mitochondrial percentage thresholding
- Gene filtering by detection
- Before/after QC visualizations

## Available images

Docker Hub repository: https://hub.docker.com/repository/docker/dnalinux/single-cell-rna-qc/general

- **`dnalinux/single-cell-rna-qc:latest`** — currently points to `1.0.0`
- **`dnalinux/single-cell-rna-qc:1.0.0`** — scanpy-based QC pipeline. Multi-arch (`linux/amd64`, `linux/arm64`).

## Building the image

```bash
cd containers/single-cell-rna-qc/1.0.0
docker build -t single-cell-rna-qc:1.0.0 .
```

## Usage

Mount the directory containing your input file and pass the input path relative to `/data`:

```bash
docker run -it --rm \
  -v /path/to/data:/data \
  dnalinux/single-cell-rna-qc:1.0.0 \
  /data/input.h5ad
```

For 10X Genomics `.h5` files:

```bash
docker run -it --rm \
  -v /path/to/data:/data \
  dnalinux/single-cell-rna-qc:1.0.0 \
  /data/raw_feature_bc_matrix.h5
```

Results are written to `<input_basename>_qc_results/` under `/data` (i.e., in your mounted host directory).

### Custom thresholds

```bash
docker run -it --rm \
  -v /path/to/data:/data \
  dnalinux/single-cell-rna-qc:1.0.0 \
  /data/input.h5ad \
  --mad-counts 4 \
  --mad-genes 4 \
  --mad-mt 2.5 \
  --mt-threshold 10
```

Run with `--help` to see all options:

```bash
docker run -it --rm dnalinux/single-cell-rna-qc:1.0.0 --help
```

## Outputs

For an input named `input.h5ad`, the default output directory `input_qc_results/` contains:

- `qc_metrics_before_filtering.png` — pre-filtering visualizations
- `qc_filtering_thresholds.png` — MAD-based threshold overlays
- `qc_metrics_after_filtering.png` — post-filtering metrics
- `input_filtered.h5ad` — filtered dataset
- `input_with_qc.h5ad` — original dataset with QC annotations

## Included scripts

The container includes three Python modules in `/opt/single-cell-rna-qc/`:

- `qc_analysis.py` — complete QC pipeline (entrypoint)
- `qc_core.py` — core QC functions
- `qc_plotting.py` — plotting functions

## License

The container packaging is Apache 2.0. The original skill scripts are provided under their own license (see the skill repository).
