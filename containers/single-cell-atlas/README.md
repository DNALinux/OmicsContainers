# Single-Cell Atlas Analysis Pipeline

This container provides a comprehensive environment for a full single-cell RNA-seq pipeline, bridging the gap between R-based and Python-based bioinformatics tools. It is designed to support workflows that go from raw count matrices to biological interpretation, including quality control, integration, clustering, and cell-type annotation.

## What is this image?

The image integrates two of the most powerful ecosystems in single-cell analysis:
- **R Stack**: Built around [Seurat](https://satijalab.org/seurat/), including [Monocle3](https://cole-trapnell-lab.github.io/monocle3/) for trajectory analysis and [CellChat](https://github.com/sqjin/CellChat) for cell-cell communication.
- **Python Stack**: Built around [Scanpy](https://scanpy.readthedocs.io/), including [scVI-tools](https://scvi-tools.org/) for probabilistic modeling and [CellTypist](https://www.celltypist.org/) for automated cell-type annotation.

## Core Capabilities

1. **Preprocessing**: QC filtering, doublet detection (Scrublet/scDblFinder).
2. **Processing**: Normalization, integration (scVI/Harmony/Seurat RPCA), and clustering.
3. **Analysis**: 
   - Automated cell-type annotation.
   - Differential expression analysis (DESeq2/PyDESeq2).
   - Trajectory mapping and pseudotime analysis (Monocle3).
   - Cell-cell communication networks (CellChat).

## Available Image

The image is available in the OmicsContainers project:
- **`single-cell-atlas:1.0.0`**

## How to use

### Run an interactive session
```bash
docker run -it -v $(pwd):/data single-cell-atlas:1.0.0
```

### Run an R script
```bash
docker run -v $(pwd):/data single-cell-atlas:1.0.0 Rscript /data/analysis.R
```

### Run a Python script
```bash
docker run -v $(pwd):/data single-cell-atlas:1.0.0 python /data/analysis.py
```

## License
Files in this repository are licensed under Apache 2.0 unless otherwise noted.
