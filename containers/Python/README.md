# Python (free-threaded, no GIL)

This directory contains Dockerfiles for **free-threaded CPython** builds, published as `dnalinux/pythonnogil`.

## What are these images?

These images are plain **CPython interpreters**, not bioinformatics tools. They are the free-threaded ("no GIL") builds of Python, in which the Global Interpreter Lock can be disabled so that threads run truly in parallel. The interpreters come from the pre-compiled standalone builds published by `astral-sh`:

https://github.com/astral-sh/python-build-standalone

The Dockerfiles compile nothing: each downloads the `freethreaded+pgo+lto` release for the target architecture, unpacks it under `/opt/python/install`, and adds `/opt/python/install/bin` to `PATH`. The build context is copied into `/scripts`, which is also the working directory.

The regular CPython 3.15 build still has the GIL. The 3.15 image here uses the free-threaded interpreter and sets `PYTHON_GIL=0`, so **no GIL is the default for every process** started from the image. An individual process can still opt back in with `python3 -X gil=1`.

## Available images

Docker Hub repository: https://hub.docker.com/repository/docker/dnalinux/pythonnogil/general

- **`dnalinux/pythonnogil:latest`** — recommended; currently points to `3.15.3`
- **`dnalinux/pythonnogil:3.15.3`** — free-threaded CPython **3.15.3** (standalone release `20261215`) on `debian:trixie-slim`, with `PYTHON_GIL=0` so the GIL is disabled by default. Multi-arch (`linux/amd64`, `linux/arm64`); the Dockerfile fails the build on any other architecture.
- **`dnalinux/pythonnogil:3.14.11`** — free-threaded CPython **3.14.11** (standalone release `20261215`) on `debian:trixie-slim`. Multi-arch (`linux/amd64`, `linux/arm64`); the Dockerfile fails the build on any other architecture.
- **`dnalinux/pythonnogil:3.13.18`** — free-threaded CPython **3.13.18** (standalone release `20261215`) on `debian:bookworm-slim`. Multi-arch (`linux/amd64`, `linux/arm64`); the Dockerfile fails the build on any other architecture.
- **`dnalinux/pythonnogil:3.15.0`**, **`3.14.8`**, **`3.13.1`** — previous standalone releases (`20261013` and `20250115`).

## Building an image

The image is already published on Docker Hub; pull the tag you need from the repository listed under **Available images**. To build it yourself instead, use any local tag you like — the `dnalinux/` prefix is only used by the project maintainers when publishing.

```bash
cd 3.15.3-no_GIL
docker build -t pythonnogil:3.15.3 .
```

The same pattern works for the other releases:

```bash
cd 3.14.11-no_GIL
docker build -t pythonnogil:3.14.11 .

cd 3.13.18-no_GIL
docker build -t pythonnogil:3.13.18 .
```

## Smoke test

```bash
docker run -it --rm dnalinux/pythonnogil:3.15.3 python3 --version
docker run -it --rm dnalinux/pythonnogil:3.15.3 python3 -c \
    'import sys; print("GIL enabled:", sys._is_gil_enabled())'
```

The second command should print `GIL enabled: False`. The included test script checks parallel thread execution:

```bash
docker run -it --rm dnalinux/pythonnogil:3.15.3 python3 /scripts/test_disablegil.py
```

## License

Python is released under the Python Software Foundation License (PSL). The Dockerfile `LABEL` records `about.license="PSL"`.
