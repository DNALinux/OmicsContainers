# pyDOCK

This directory contains Dockerfiles for **pyDOCK**, an all-in-one UCSF DOCK 3.8 molecular docking toolkit in Python.

## What is pyDOCK?

**pyDOCK** (https://github.com/docking-org/pyDOCK) is a Python port of UCSF DOCK (currently 3.8) bundled into an all-inclusive package, runnable from the command line or Python. It provides receptor grid preparation (`blastermaster`, `DockOpt`), ligand sourcing from ZINC22 or building from 2D SMILES (`MolSanitizer`), pose scoring, and docking with either the pyDOCK Python/Numba engine or the original Fortran DOCK executable.

The Python distribution is named `ucsf-dock` on PyPI and provides the `pydock` command. It requires Python 3.11+ and ships precompiled Linux wheels for `x86_64` and `aarch64` (glibc 2.28+).

## Available images

Docker Hub repository: https://hub.docker.com/repository/docker/dnalinux/pydock/general

- **`dnalinux/pydock:latest`** — currently points to `0.9.0-pip`
- **`dnalinux/pydock:0.9.0-pip`** — pyDOCK (`ucsf-dock`) **0.9.0** installed with `pip` into a virtual environment at `/pyDOCK` on `debian:trixie-slim`. Multi-arch (`linux/amd64`, `linux/arm64`), runs as the unprivileged user `dnalinux`, working directory `/home/dnalinux`, and puts `pydock` on `PATH`.

## Building the image

The image is intended for Docker Hub; pull the tag you need or build it yourself with any local tag. The `dnalinux/` prefix identifies the images published by the project maintainers.

The Dockerfile copies the example receptor/ligand pair from `testdata/`, so
build with `containers/pyDOCK/` as the Docker build context:

```bash
cd containers/pyDOCK
docker build -f 0.9.0-pip/Dockerfile -t pydock:0.9.0-pip .
```

To build for both architectures with buildx:

```bash
cd containers/pyDOCK
docker buildx build --platform linux/amd64,linux/arm64 \
    -f 0.9.0-pip/Dockerfile -t pydock:0.9.0-pip .
```

## Smoke test

```bash
docker run -it --rm dnalinux/pydock:0.9.0-pip pydock --version
docker run -it --rm dnalinux/pydock:0.9.0-pip pydock --help
```

Test ligand building (writes `apap.db2.gz` in the current directory):

```bash
docker run -it --rm -v $(pwd):/home/dnalinux dnalinux/pydock:0.9.0-pip \
    pydock ligand build 'CC(=O)Nc1ccc(O)cc1' -o apap.db2.gz
```

## Usage

The image includes an example receptor/ligand pair from the upstream pyDOCK
test suite at `/usr/local/share/pyDOCK/testdata/` (`rec.pdb` and
`xtal-lig.pdb`). It is also kept in this repository under `testdata/`.

Mount a directory to receive the output/dockfiles at `/home/dnalinux` and run pyDOCK:

```bash
# Prepare receptor grids and matching spheres from the bundled receptor/ligand test pair
docker run -it --rm -v $(pwd):/home/dnalinux dnalinux/pydock:0.9.0-pip \
    pydock blastermaster run setup \
    --rec /usr/local/share/pyDOCK/testdata/rec.pdb \
    --lig /usr/local/share/pyDOCK/testdata/xtal-lig.pdb

# Or use your own receptor/ligand PDB pair in the mounted directory
docker run -it --rm -v $(pwd):/home/dnalinux dnalinux/pydock:0.9.0-pip \
    pydock blastermaster run setup --rec rec.pdb --lig xtal-lig.pdb

# Build a DB2 ligand file from SMILES
docker run -it --rm -v $(pwd):/home/dnalinux dnalinux/pydock:0.9.0-pip \
    pydock ligand build 'CC(=O)Nc1ccc(O)cc1' -o apap.db2.gz

# Dock a local ligand directory into the prepared grids
docker run -it --rm -v $(pwd):/home/dnalinux dnalinux/pydock:0.9.0-pip \
    pydock dock setup/dockfiles ligands/ -o screen/ -j 4
```

Add `--engine fortran` to `pydock dock` to use the bundled Fortran DOCK executable instead of the default Numba engine. The Python API is available in the same environment:

```bash
docker run -it --rm -v $(pwd):/home/dnalinux dnalinux/pydock:0.9.0-pip \
    /pyDOCK/bin/python -c 'import pydock; print(pydock.__file__)'
```

## Notes

- The wheel bundles the native DOCK utilities (`dock`, `reduce`, `dms`, `chemgrid`, `qnifft`, `sphgen`, and others) inside the installed `pydock` package, along with its Python dependencies (`numpy`, `numba`, `pandas`, `scipy`, `matplotlib`, `seaborn`, `plotly`, `networkx`, `PyYAML`, `yamale`, `xmltodict`). `MolSanitizer` and `rdkit` are installed automatically for ligand building and pose scoring.
- `pydock blastermaster` takes roughly 10–30 minutes for a standard setup. `pydock zinc` and `pydock dock` with `s3://` or `https://` ligand URLs need outbound network access (do not pass `--network=none`); local docking and ligand building run offline.
- `pydock dock` output (`scores.csv.gz`, `poses.mol2.gz`) is written to the mounted directory, so make sure it is writable by the container user.

## License

pyDOCK is released under the BSD-3-Clause license (the upstream repository also includes `LICENSE-THIRD-PARTY` for bundled components). The Dockerfile records `about.license="BSD-3-Clause"`.
