# Spindle

This directory contains Dockerfiles for **Spindle**, a genome browser written in Rust and compiled to WebAssembly.

## What is Spindle?

**Spindle** (https://github.com/google/spindle) is a genome browser that runs entirely in the browser. The alignment, variant, coverage and reference parsing is done by a Rust crate compiled to WebAssembly, so the container never reads your data: the browser fetches the tracks itself over HTTP and parses them locally.

The image is a static file server. It serves the Spindle application on port `8080`, and it also serves a directory of genomic data that you mount into the container, so that the browser can read BAM, CRAM, VCF, BigWig and FASTA files over HTTP with byte-range support.

Spindle is developed by Google. It is not an official Google product.

## Available images

Docker Hub repository: https://hub.docker.com/repository/docker/dnalinux/spindle/general

- **`dnalinux/spindle:latest`** — recommended; currently points to `0.2.0-src`
- **`dnalinux/spindle:0.2.0-src`** — Spindle **0.2.0** built from the `v0.2.0` source archive (SHA-256 pinned in the Dockerfile). Multi-arch (`linux/amd64`, `linux/arm64`), runs as the unprivileged user `dnalinux`, exposes port `8080`.
- **`dnalinux/spindle:0.2.0-bin`** — Spindle **0.2.0** using the `spindle_standalone.html` bundle published with the upstream release (SHA-256 pinned, and cross-checked against the published checksum file). Same runtime as `0.2.0-src`, built in seconds.
- **`dnalinux/spindle:0.1.0-src`** — Spindle **0.1.0** built from the `v0.1.0` source archive (SHA-256 pinned in the Dockerfile). The Rust crate is compiled to `wasm32-unknown-unknown` with `rust:1.90-slim-trixie`, processed with the `wasm-bindgen` CLI, and bundled into a single self-contained HTML file by the upstream `bundle_standalone_html.py` script. The runtime is `debian:trixie-slim` with nginx. Multi-arch (`linux/amd64`, `linux/arm64`), runs as the unprivileged user `dnalinux`, exposes port `8080`.
- **`dnalinux/spindle:0.1.0-bin`** — Spindle **0.1.0** using the `spindle_standalone.html` bundle published with the upstream release (SHA-256 pinned, and cross-checked against the checksum file published by upstream). Same runtime as `0.1.0-src`, built in seconds instead of minutes.

Both images contain the same application and serve the same mounted data directory. The only difference is where the HTML bundle comes from.

## Running the browser

```bash
docker run -d --name spindle -p 8080:8080 dnalinux/spindle:0.2.0-src
```

Then open http://localhost:8080.

To load your own data, mount a directory with your genomic files into `/data` and point Spindle at the files over HTTP:

```bash
docker run -d --name spindle -p 8080:8080 \
    -v "$(pwd)/mydata:/data:ro" \
    dnalinux/spindle:0.2.0-src
```

Then, in the Spindle interface, enter the URL of the track you want to load:

```
http://localhost:8080/data/sample.bam
```

The mounted directory is also browsable at http://localhost:8080/data/, which is a convenient way to check the exact file names.

## Index files

Spindle looks for the index of a track next to the track itself. The names it tries, in order, are:

| Track | Index files tried |
|---|---|
| `sample.bam` | `sample.bam.bai`, `sample.bai`, `sample.bam.csi`, `sample.csi` |
| `sample.cram` | `sample.cram.crai`, `sample.crai` |
| `calls.vcf.gz` | `calls.vcf.gz.tbi`, `calls.vcf.gz.csi`, `calls.vcf.tbi`, `calls.vcf.csi` |
| `calls.bcf` | `calls.bcf.csi` first, then `calls.bcf.tbi` |
| `ref.fa` | `ref.fa.fai`, plus `ref.fa.gzi` if the FASTA is bgzipped |

The default names produced by `samtools index`, `samtools faidx` and `tabix -p vcf` are all accepted, so an existing BAM directory usually needs no changes:

```bash
samtools index sample.bam
tabix -p vcf calls.vcf.gz
samtools faidx ref.fa
```

## Notes on the runtime

The container runs as the unprivileged user `dnalinux`, so nginx needs writable scratch directories; the bundled `nginx.conf` points them at `/tmp`.

nginx serves the application and the mounted data with permissive CORS headers, so the same bundle also works when it is opened from a copy of `spindle_standalone.html` on your local disk, or from a different host. The `Content-Range` header is explicitly exposed, because the WebAssembly worker reads it to work out the size of a remote file.

The data is served read-only, and Spindle never writes to the mounted directory.

## Building the image

The image is already published on Docker Hub; pull the tag you need from the repository listed under **Available images**. To build it yourself instead, use any local tag you like — the `dnalinux/` prefix is only used by the project maintainers when publishing.

```bash
cd 0.2.0-src
docker build -t spindle:0.2.0-src .
```

For a multi-arch build use buildx with `--platform` and `--push`:

```bash
cd 0.2.0-src
docker buildx build --platform linux/amd64,linux/arm64 \
    -t dnalinux/spindle:0.2.0-src --push .
```

The `0.2.0-src` build downloads the upstream source archive and its Rust dependencies from crates.io, so it needs network access. It installs the `wasm-bindgen` CLI from the prebuilt static binaries published by the wasm-bindgen project; the version of that CLI must match the `wasm-bindgen` crate version in the upstream `Cargo.lock`, so both have to be bumped together when upstream updates it.

The upstream build script checks the finished bundle for accidentally embedded local paths and fails if it finds any. Because the Rust toolchain image installs the crate registry outside the home directory, the build sets `CARGO_HOME=/build/.cargo` so that the registry paths are rewritten along with the rest of the paths; without this the check fails and the build aborts.

## Smoke test

```bash
docker run --rm -d --name spindle -p 8080:8080 dnalinux/spindle:0.2.0-src
curl -sI http://localhost:8080/ | head -1
curl -s -D - -o /dev/null -H 'Range: bytes=0-1023' http://localhost:8080/data/sample.bam | head -1
```

The first command must print `HTTP/1.1 200 OK` and the second `HTTP/1.1 206 Partial Content`. The 206 is the part that matters: the browser worker seeks within a BAM or VCF with ranged requests, so a server that answers 200 with the whole file will not work.

## Caveats

Spindle is a young project. The first release was published on 2026-12-07, releases are still infrequent (0.1.0 and 0.2.0), and the file formats and interface may change. Pin the tag.

The open-source tree contains no server binary — the HTTP server referenced in upstream's own source is not part of the published code — so there is no headless or batch mode. The browser does all the parsing, which means the browser's memory and CPU limits, rather than the container's, are what matter for large files.

The container does not read the data. nginx only serves bytes. Remote URLs that Spindle loads directly, such as the `gs://` and `https://` locations in the bundled presets, are fetched by the browser and have to be reachable from it, not from the container.

The CORS headers on `/data/` are permissive, so any origin can read the mounted data while the container runs. Bind to `127.0.0.1` (`-p 127.0.0.1:8080:8080`) if that matters, and do not run it on a shared host.

The multi-file bundle shipped in the `0.2.0-src` image under `/usr/share/spindle/static/` is there for users who want to host the application themselves. Its `index.html` refers to its assets by absolute path, so it only works when served from the root of a domain. The standalone bundle that the container serves at `/` has no such constraint.

## License

Spindle is released under the Apache License 2.0 by Google LLC. The upstream `LICENSE` is installed at `/usr/share/spindle/LICENSE`. The bundle embeds the notices of the third-party crates it is built on; they are shown in the Spindle interface, and are also installed at `/usr/share/spindle/third_party_notices.txt`.
