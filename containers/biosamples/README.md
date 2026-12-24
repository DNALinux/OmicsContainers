# biosamples

This directory contains the Dockerfile for **biosamples v2.0.0**, a containerized
reference corpus and service for 106 bioinformatics file formats: real sample files,
format walkthroughs, an MCP server, a web app/REST API, format detection and structural
validation, fixture export, and a Claude skill.

## What is biosamples?

[biosamples](https://github.com/DNALinux/biosamples) is a reference collection of real
sample files for bioinformatics file formats. Each format has one folder inside
`formats/` containing example files and a README with background, a line-by-line or
field-by-field walkthrough, gotchas, provenance and sources. Release v2.0.0 adds a
self-contained application under `app/` and separates the corpus from the service.

- Upstream repository: https://github.com/DNALinux/biosamples
- Release: `v2.0.0` — https://github.com/DNALinux/biosamples/releases/tag/v2.0.0
- Release commit: `f94a0c4774dde9d746bc6cb296feabb6bc45dda0`
- License: MIT (the sample files retain the licenses of their original sources)
- Corpus size: 106 formats, 385 sample files, 198,738,012 bytes

The container is built from the GitHub release tarball
(`archive/refs/tags/v2.0.0.tar.gz`), whose SHA256 is pinned and verified at build time
(`3f9cbecc242c8d8ba2625de61014e43b57a5fd475b7631496f63071783a1238d`).

## Available images

Docker Hub repository: https://hub.docker.com/r/dnalinux/biosamples

- **`dnalinux/biosamples:2.0.0-src`** — published multi-arch image (`linux/amd64`,
  `linux/arm64`, digest `sha256:b0b648049a28a2a9192d31ee14e3cac6adbbb5dba6a6e8a8dfe83f971078e81d`).
  Built from the `v2.0.0` release source with Python 3.12 on `python:3.12-slim-trixie`;
  runs as the unprivileged user `biosamples`, exposes port `8000`. The earlier
  `dnalinux/biosamples:latest` tag is the pre-refactor image.

Pull the image with:

```bash
docker pull dnalinux/biosamples:2.0.0-src
```

### What is inside the image

| Path | Contents |
|---|---|
| `/srv/biosamples/corpus` | 106 format folders (385 sample files + per-format READMEs), read-only at runtime |
| `/srv/biosamples/catalog/catalog.json` | Generated catalog: format metadata, file list, sizes, SHA256 hashes, sources |
| `/srv/biosamples/app` | Application code, scripts, tests, `pyproject.toml`, `Dockerfile`, `compose.yaml` |
| `/srv/biosamples/app/skill/biosamples` | Claude skill (`SKILL.md` + generated references for all 106 formats) |
| `/srv/biosamples/catalog` | Writable catalog directory (owned by `biosamples`) |
| `/work` | Writable volume for uploads and exported fixtures |
| `/usr/share/doc/biosamples/LICENSE` | Upstream MIT license |

The image installs the Python package and its runtime dependencies (`fastapi`, `uvicorn`,
`jinja2`, `python-multipart`, `markdown-it-py`, `mcp`, `h5py`) from the release. The
final image is about 705 MB on `linux/arm64`.

### Services

Starting the container with the default command runs one process serving:

- **Web app**: http://localhost:8000 — searchable catalog of the 106 formats, rendered
  README pages, sample preview (text/hex) and downloads, detect/validate upload forms,
  fixture zip downloads.
- **REST API**: `/api/formats`, `/api/search`, `/api/formats/{slug}`,
  `/api/formats/{slug}/files`, `/api/formats/{slug}/preview/{path}`, `POST /api/detect`,
  `POST /api/validate`, `GET|POST /api/fixtures`, `/healthz`.
- **MCP server (streamable HTTP)** at `/mcp`, with 9 tools: `list_formats`,
  `search_formats`, `get_format`, `list_samples`, `read_sample`, `detect_format`,
  `validate_file`, `export_fixture`, `export_fixtures`.
- **CLI**: `biosamples serve`, `mcp`, `detect`, `validate`, `fixture`, `list`,
  `build-catalog`.

`docker run ... biosamples mcp` runs the MCP server over stdio instead.

## Building the image

From the `2.0.0-src/` directory:

```bash
cd 2.0.0-src
docker build -t biosamples:2.0.0-src .
```

The build downloads the upstream release tarball and verifies its SHA256, installs the
Python package, copies the corpus and app, and regenerates the catalog and skill
references inside the image. It needs network access to GitHub and PyPI.

For a multi-arch build with buildx:

```bash
cd 2.0.0-src
docker buildx build --platform linux/amd64,linux/arm64 \
    -t dnalinux/biosamples:2.0.0-src --push .
```

(Remove `--push` and add `--load` for a single-platform local test build.)

## Running the container

```bash
docker run -d --name biosamples -p 8000:8000 \
    -v "$PWD/work:/work" dnalinux/biosamples:2.0.0-src
```

Then open http://localhost:8000. Uploads are capped at 10 MB and processed in memory;
nothing is written into the read-only corpus. Export fixtures and place files for
detect/validate on the host by mounting a directory at `/work`.

```bash
# Export real samples into the mounted /work directory
docker run --rm -v "$PWD/work:/work" dnalinux/biosamples:2.0.0-src \
    fixture fastq --out /work/fastq

# CLI detection / validation inside the container
docker run --rm dnalinux/biosamples:2.0.0-src \
    detect /srv/biosamples/corpus/fastq/example.fastq
docker run --rm dnalinux/biosamples:2.0.0-src \
    validate /srv/biosamples/corpus/fastq/example.fastq --format fastq
```

### MCP over stdio

```bash
docker run -i --rm -v "$PWD/work:/work" dnalinux/biosamples:2.0.0-src mcp
```

Example Claude Code / Agent SDK MCP configuration:

```json
{
  "mcpServers": {
    "biosamples": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "-v", "/absolute/path/to/work:/work", "dnalinux/biosamples:2.0.0-src", "mcp"]
    }
  }
}
```

Or connect over HTTP once the container is running: `http://localhost:8000/mcp`.

### Using the skill

The skill is inside the image at `/srv/biosamples/app/skill/biosamples/SKILL.md` with
generated references under `references/format-index.md` and
`references/formats/<slug>.md`. Extract it to use with an agent:

```bash
docker run --rm --entrypoint tar dnalinux/biosamples:2.0.0-src \
    -cf - -C /srv/biosamples/app/skill/biosamples . | tar -xf - -C ./biosamples-skill
```

The skill tells the agent how to use the MCP tools and falls back to the bundled README
copies when MCP is unavailable.

## Smoke test

Both architectures were built and tested: `linux/arm64` natively on Apple Silicon and
`linux/amd64` via buildx emulation.

```bash
docker run -d --rm --name biosamples -p 8000:8000 \
    -v "$PWD/work:/work" dnalinux/biosamples:2.0.0-src
curl -s http://localhost:8000/healthz
# {"status":"ok","stats":{"formats":106,"files":385,"bytes":198738012}}

curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8000/formats/fastq
# 200

# Export a real FASTQ sample from the image into ./work, then upload it to the API
docker run --rm -v "$PWD/work:/work" dnalinux/biosamples:2.0.0-src \
    fixture fastq --file example.fastq --out /work/fastq

curl -s -F file=@work/fastq/fastq/example.fastq http://localhost:8000/api/detect
# top candidate: fastq, confidence high

curl -s -F file=@work/fastq/fastq/example.fastq -F format=fastq \
    http://localhost:8000/api/validate
# "valid": true

docker run --rm dnalinux/biosamples:2.0.0-src mcp --selftest
# lists all 9 MCP tools
```

Fixture export from the running image was verified on a mounted volume: the exported
`fastq/example.fastq` has SHA256
`10bc5b39327a363b0019193c9823bc424a6d5706197688fdbdd45023a1481a0c`, matching the source
file. The corpus directory is not writable by the `biosamples` user
(`touch /srv/biosamples/corpus/fastq/x` fails with permission denied). The MCP
streamable-HTTP endpoint responds to `initialize` at `/mcp`.

## Notes and limitations

- No authentication or rate limiting is built in. The app is intended for local or
  trusted use; put Cloudflare Access, a reverse proxy with basic auth, or a firewall in
  front before exposing port 8000 publicly.
- The image is about 705 MB because it bakes in the full corpus (including the 47 MB
  `fasta/TAIR10_cds_20101214_updated` and other large real-world files); it works
  offline.
- All corpus sample files retain their original source licenses and provenance, listed
  in each format README and in `/srv/biosamples/README.md`.

## Updating to a new upstream release

Create a new directory named after the new release (e.g. `2.0.1-src`), copy `Dockerfile`
into it, and update `BIOSAMPLES_VERSION`, `BIOSAMPLES_SHA256` (download the new tag
tarball and hash it), `software.version`, `upstream.version`, and the README sections
above. Rebuild and rerun the smoke test on both architectures.
