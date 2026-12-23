# protein-figure-skill

This directory contains the Dockerfile for **protein-figure-skill**, a container for the [protein-figure-skill](https://github.com/WUWeifeng710/protein-figure-skill) agent skill: publication-ready 3D protein and nucleic-acid structure figures rendered with [PyMOL-PUB](https://github.com/BGI-SynBio/PyMOL-PUB) (Bioinformatics 2024, btae139) on top of the open-source **PyMOL 2.5.0**.

## What is protein-figure-skill?

The upstream repository is an AI agent skill rather than a program: `SKILL.md` tells the agent how to render a figure, and `templates/` holds 17 recipes (3 PyMOL-PUB class templates + 14 direct-`cmd` recipes), each a `.yaml` description paired with a parameterized `.py` script. A `smoke_test.py` checks that the Python environment is usable. There is no `pip install` of the skill itself.

- Source code: https://github.com/WUWeifeng710/protein-figure-skill
- Underlying library: https://github.com/BGI-SynBio/PyMOL-PUB
- Citation: Chen et al., *PyMOL-PUB: a tool for publication-quality protein structure figures*, Bioinformatics 2024, btae139

The skill has hard version requirements that shape this image:

- **PyMOL must be exactly 2.5.0.** PyPI's `pymol-open-source` only has 3.x alphas, so PyMOL is installed from conda-forge's `pymol-open-source=2.5.0` into a Python 3.11 environment. conda-forge publishes 2.5.0 for `linux-64` only, so this image is **linux/amd64 only**.
- **PyMOL-PUB 1.2** is installed with `--no-deps`, because its declared dependency on PyPI's `pymol` cannot be resolved (the PyPI `pymol` package has no distribution files). Its runtime dependencies (`pillow`, `biopython`, `matplotlib`, `scipy`, with `numpy<2`) are pinned explicitly instead.

The upstream repository has no releases or tags, so the source is pinned by commit SHA (`a5208c1a4c045b3e47ab084c5a97f0fa1386e341`) and SHA256-verified at build time.

## Available images

Docker Hub repository: https://hub.docker.com/repository/docker/dnalinux/protein-figure-skill/general

- **`dnalinux/protein-figure-skill:a5208c1`** — protein-figure-skill at upstream commit `a5208c1`, with PyMOL 2.5.0 (conda-forge) and PyMOL-PUB 1.2. Published to Docker Hub (`linux/amd64`, digest `sha256:ca57454c9b8a971d0cbda83bb617c6edbb41c76d13a268cd28f2a341025322c9`). The full skill tree is at `/opt/protein-figure-skill/` (`SKILL.md`, `templates/`, `smoke_test.py`, `guides/`). Single-arch (`linux/amd64`), runs as `root`. Rendering is headless: PyMOL's `pymol2` API starts and ray-traces with no display using Mesa's software GL libraries, with no X server needed. The conda environment is built in a separate stage and copied into the runtime image, so the Miniconda base and caches are not shipped.

Pull the image with:

```bash
docker pull dnalinux/protein-figure-skill:a5208c1
```

**Note on licensing:** PyMOL-PUB is GPL-3.0. (The skill's README says PyMOL-PUB is MIT, but the PyMOL-PUB repository and PyPI metadata both state GPL.) PyMOL open-source is BSD-3-Clause, and the skill repository itself has no LICENSE file.

## Sample figures

Every image below was rendered with this container from PDB entry [1AY7](https://www.rcsb.org/structure/1AY7) using the bundled templates.

<table>
<tr>
<td align="center"><img src="img/active_site.png" width="360" alt="Active site close-up"><br><code>active_site_highlight</code> — key residues as sticks,<br>translucent cartoon environment, polar contacts</td>
<td align="center"><img src="img/pastel_cartoon_surface.png" width="360" alt="Pastel cartoon and surface"><br><code>pastel_cartoon_surface</code> — pastel chain-coloured<br>cartoon with a milky translucent surface</td>
<td align="center"><img src="img/goodsell_style.png" width="360" alt="Goodsell style spheres"><br><code>goodsell_style</code> — flat pastel spheres,<br>Goodsell-style illustration look</td>
</tr>
<tr>
<td align="center"><img src="img/ppi_interface.png" width="360" alt="Protein-protein interface"><br><code>ppi_interface</code> — interface residues as sticks<br>over translucent interface surfaces</td>
<td align="center"><img src="img/smoke_default.png" width="360" alt="PyMOL-PUB default structure image"><br><code>smoke_test.py</code> — PyMOL-PUB<br><code>DefaultStructureImage</code> surface + cartoon render</td>
<td align="center"><img src="img/smoke_figure.png" width="360" alt="PyMOL-PUB Science layout figure"><br><code>smoke_test.py</code> — PyMOL-PUB <code>Figure</code><br>multi-panel Science full-width layout</td>
</tr>
</table>

## Building the image

From the `a5208c1/` directory:

```bash
cd a5208c1
docker build --platform linux/amd64 -t protein-figure-skill:a5208c1 .
```

The upstream tarball is fetched from GitHub and checksum-verified on every build; no upstream files are vendored in this repository. The Python environment is built in a separate stage (`conda-env`) and only `/opt/miniconda3/envs/protein-figure` is copied into the runtime image, so the Miniconda base and package caches are not shipped; the final image is about 1.97 GB. Multi-arch builds are not possible with conda-forge packages alone, since PyMOL 2.5.0 has no `linux-aarch64` build.

## Smoke test

The image was built and tested for `linux/amd64` on Docker Desktop (Apple Silicon emulation). Both the bundled smoke test and one direct-cmd recipe were verified:

```bash
# Smoke test: prints "OK: 4 objects verified" and writes 4 PNGs
docker run --rm -v $(pwd):/ftmp -w /ftmp dnalinux/protein-figure-skill:a5208c1 \
    protein-figure smoke-test 1AY7.pdb

# Recipe test: active_site_highlight.py adapted to ./1AY7.pdb writes a 1600x1600 PNG
docker run --rm -v $(pwd):/ftmp -w /ftmp dnalinux/protein-figure-skill:a5208c1 \
    protein-figure run active_site_test.py
```

PyMOL 2.5.0 renders headless with `pymol2` and Mesa's software GL libraries; no X server or Xvfb is required. Startup is slow under amd64 emulation, but ray renders take only a few seconds.

### Updating to a new upstream commit

Create a new directory named after the new short commit SHA, copy `Dockerfile` and `protein-figure` into it, and update `SKILL_COMMIT`, `SKILL_SHA256` (download the new commit tarball and hash it) and `software.version` / `upstream.version`.

## Running the skill

Mount a directory containing your PDB files and an output location, and run a script from it:

```bash
# Smoke test: produces smoke_default.png, smoke_highlight.png, smoke_arrow.png, smoke_figure.png
docker run --rm -v $(pwd):/ftmp -w /ftmp dnalinux/protein-figure-skill:a5208c1 \
    protein-figure smoke-test 1AY7.pdb

# Run a recipe: copy a template .py into the mounted directory, edit PDB / chains /
# residues / SAVE_PATH at the top, then run it
cp /path/to/templates/active_site_highlight.py .
docker run --rm -v $(pwd):/ftmp -w /ftmp dnalinux/protein-figure-skill:a5208c1 \
    protein-figure run active_site_highlight.py
```

The `protein-figure` wrapper accepts:

| Command | Action |
|---|---|
| `protein-figure list` | List the bundled template recipes |
| `protein-figure smoke-test PDB` | Run the skill's `smoke_test.py` on a PDB file |
| `protein-figure run SCRIPT [ARGS...]` | Run a template or user script with the environment's Python |
| `protein-figure python ARGS...` | Run the environment's Python directly |

The skill documentation (`SKILL.md`), the recipe catalog (`templates/_registry.md`) and the guide PDFs (`guides/`) are available inside the container at `/opt/protein-figure-skill/`, and can be read from the host after extracting the tree:

```bash
docker run --rm dnalinux/protein-figure-skill:a5208c1 \
    tar -cf - -C /opt/protein-figure-skill . | tar -xf - -C ./protein-figure-skill
```

For an agent that runs the skill, the workflow is: read `SKILL.md` and `templates/_registry.md`, copy the chosen recipe into the working directory, edit its parameters, and run it through `protein-figure run`. The image has no display, so PyMOL's `ray()` tracing and `png()` output are the rendering paths. The smoke test's `molpub` calls require a structure path containing a slash and a dot; the wrapper turns a bare filename such as `1AY7.pdb` into an absolute path so it works from the mounted directory.
