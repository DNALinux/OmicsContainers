# LOSAT

This directory contains Dockerfiles for **LOSAT** (LOcal Sequence Alignment Tool), a miniaturized reimplementation of the NCBI BLAST algorithm.

## What is LOSAT?

**LOSAT** (https://github.com/satoshikawato/LOSAT) is a fast, drop-in Rust implementation of the local search programs and database tools of NCBI BLAST+ 2.17.0, plus `rpsbproc`, in one standalone executable with no BLAST+ installation or NCBI libraries needed. It provides 22 programs, including `blastn`, `blastp`, `blastx`, `tblastn`, `tblastx`, `psiblast`, `deltablast`, `rpsblast`, `rpstblastn`, `makeblastdb`, `blastdbcmd`, masking tools, `blast_formatter`, and `rpsbproc`.

LOSAT reads databases in NCBI BLAST+ formats 4 and 5, reads `.gz`, `.bz2`, and `.zst` FASTA directly, and can install NCBI program-name shims with `losat --install-shims`.

## Available images

Docker Hub repository: https://hub.docker.com/repository/docker/dnalinux/losat/general

- **`dnalinux/losat:latest`** — currently points to `0.2.0-bin`
- **`dnalinux/losat:0.2.0-bin`** — LOSAT **0.2.0** from the upstream Linux release archive (`LOSAT-0.2.0-x86_64-unknown-linux-gnu.tar.gz` or `LOSAT-0.2.0-aarch64-unknown-linux-gnu.tar.gz`, SHA256 verified) on `debian:trixie-slim`. Multi-arch (`linux/amd64`, `linux/arm64`), runs as the unprivileged user `dnalinux`, working directory `/home/dnalinux`, with `losat` on `PATH` and NCBI-compatible shims installed in `/usr/local/bin`.

## Building the image

The image is intended for Docker Hub; pull the tag you need or build it yourself with any local tag. The `dnalinux/` prefix identifies the images published by the project maintainers:

```bash
cd 0.2.0-bin
docker build -t losat:0.2.0-bin .
```

To build for both architectures with buildx:

```bash
cd 0.2.0-bin
docker buildx build --platform linux/amd64,linux/arm64 -t losat:0.2.0-bin .
```

## Smoke test

```bash
docker run -it --rm dnalinux/losat:0.2.0-bin losat --version
docker run -it --rm dnalinux/losat:0.2.0-bin losat blastn -help | head
```

The version output should be `losat 0.2.0`.

## Usage

Mount your data directory at `/home/dnalinux`:

```bash
# Search a query FASTA directly against a subject FASTA (tab-separated output)
docker run -it --rm -v "$(pwd)":/home/dnalinux dnalinux/losat:0.2.0-bin \
    losat blastn -query query.fna -subject subject.fna -outfmt 6

# Build a protein BLAST database and search it with multiple threads
docker run -it --rm -v "$(pwd)":/home/dnalinux dnalinux/losat:0.2.0-bin \
    sh -c 'losat makeblastdb -in subject.faa -dbtype prot -out subject_db && \
           losat blastp -query query.faa -db subject_db -evalue 1e-5 -num_threads 4 -outfmt 6'
```

The image installs NCBI program-name shims in `/usr/local/bin` during the build, so the BLAST+ names also work directly:

```bash
docker run -it --rm -v "$(pwd)":/home/dnalinux dnalinux/losat:0.2.0-bin \
    blastn -query query.fna -subject subject.fna -outfmt 6
```

To install shims in another directory inside a container, run `losat --install-shims DIR` and prepend `DIR` to `PATH`.

## Notes

- LOSAT output matches NCBI BLAST+ 2.17.0 on the release test set apart from version lines (`BLASTN (LOSAT 0.2.0)` instead of `BLASTN 2.17.0+`) and documented differences. Unsupported NCBI options are refused with an error rather than silently ignored.
- Local searches require no network access. `BLASTDB` is respected, and NCBI BLAST+ databases can be mounted and searched directly.
- The binary is a single self-contained executable; no BLAST+ installation or NCBI libraries are needed.

## License

LOSAT's own work is licensed under the MIT License (`LICENSE` in `/usr/local/share/doc/losat/` and the upstream repository). NCBI BLAST+ code is in the US public domain; third-party components keep their notices in `THIRD_PARTY_NOTICES` and `THIRD_PARTY_LICENSES`, also included in the image.
