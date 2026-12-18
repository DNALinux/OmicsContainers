# via-align

This directory contains Dockerfiles for **via-align**, a tool for fast search and alignment of protein structures.

## What is via-align?

**via-align** (https://github.com/anthropics/via-align) finds and aligns similar protein structures. A **search** ranks hits for each query, and an **alignment** then aligns every hit and reports a Z-score. It reads PDB and mmCIF files, plain or `.gz`, and supports both experimental structures and predicted models.

## Available images

- **`dnalinux/via-align:0.3.1-conda`** — via-align **0.3.1** built from source on `debian:trixie-slim`. Multi-arch (`linux/amd64`, `linux/arm64`). The runtime dependency `mkdssp` (from the `dssp` package) is installed from `conda-forge` into a Miniconda environment at `/opt/miniconda3/envs/via-align`.

## Building the image

The image is already published on Docker Hub; pull the tag you need from the repository listed under **Available images**. To build it yourself instead, use any local tag you like — the `dnalinux/` prefix is only used by the project maintainers when publishing.

```bash
cd 0.3.1-conda
docker build -t via-align:0.3.1-conda .
```

To build for both architectures with buildx:

```bash
cd 0.3.1-conda
docker buildx build --platform linux/amd64,linux/arm64 -t via-align:0.3.1-conda .
```

## Smoke test

```bash
docker run -it --rm dnalinux/via-align:0.3.1-conda via-align version
docker run -it --rm dnalinux/via-align:0.3.1-conda via-align --help
```

## Usage

Mount a directory with your structures and run via-align:

```bash
docker run -it --rm -v $(pwd):/home/dnalinux dnalinux/via-align:0.3.1-conda \
    via-align query.pdb target_folder/
```

Example: align the bundled test structures:

```bash
docker run -it --rm dnalinux/via-align:0.3.1-conda \
    via-align /usr/local/share/via-align/example/1mbo.cif /usr/local/share/via-align/example/1ash.cif
```

## Notes

- The container builds via-align with `FORMS=all`, so the resulting image contains every processor form for its architecture. The via-align launcher selects the appropriate form at runtime.
- `mkdssp` must be on `PATH` for via-align to run. It is provided by the `dssp` package from `conda-forge` in the `via-align` conda environment.

## License

via-align is released under the Apache-2.0 license.
