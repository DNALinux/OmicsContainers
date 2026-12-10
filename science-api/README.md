# science-api

This directory contains the Dockerfile for **science-api**, a runtime for the HTTP API clients from the [Google DeepMind science-skills](https://github.com/google-deepmind/science-skills) collection.

## What is science-api?

The upstream science-skills repository holds 40 skills for AI agents. They are written as Python scripts that call public REST APIs — UniProt, Ensembl, PubMed, ChEMBL, gnomAD, GTEx, the Human Protein Atlas, Open Targets and so on — and the upstream entry point is `uv run scripts/foo.py` on the host, with dependencies resolved from PEP 723 inline metadata on every invocation.

Tonina runs skills as containers instead, so those scripts need a runtime. Of the 40 upstream skills, **32 are pure HTTP clients**: no native binaries, no subprocess calls, and no dependencies beyond `polite-http` (plus `python-dotenv` for the eight scripts that read a `.env` file). Building 32 near-identical images would be duplication, so this image carries one runtime and all 32 skills' scripts.

The other 8 upstream skills are deliberately left out, because they need a different runtime and are covered elsewhere or not at all:

| Upstream skill | Why it is not here |
|---|---|
| `alphagenome_atlas_website_links`, `alphagenome_single_variant_analysis`, `alphagenome_variant_impact_score` | Need the `alphagenome` SDK, jax and pyarrow |
| `predictingthepast` | Needs jax and the Aeneas/Ithaca model checkpoints |
| `pymol` | Needs PyMOL with OSMesa, and has no arm64 wheel |
| `credentials` | Prose and a shell `grep`; no image needed |
| `uv` | The package manager this image already replaces |
| `workflow_skill_creator` | Pure prose |

## Available images

Docker Hub repository: https://hub.docker.com/repository/docker/dnalinux/science-api/general

- **`dnalinux/science-api:1.0.0`** — the image described above, built from `debian:trixie-slim` with Python 3.13 in a virtual environment at `/opt/science/venv`. The scripts of the 32 API skills are installed at `/skills/<skill_name>/scripts/`, with their `references/` directories alongside. Multi-arch (`linux/amd64`, `linux/arm64`), runs as `root`.

The image version `1.0.0` is the version of this container. The upstream skills version it carries is recorded in the image labels as `upstream.version` and is pinned in the Dockerfile through `SCIENCE_SKILLS_VERSION` and `SCIENCE_SKILLS_SHA256`; bumping either requires a new image tag.

## Building the image

The scripts are not vendored in this repository. They are downloaded from the upstream release tag at build time and checksum-verified, the same way the other containers here fetch their upstream sources.

```bash
cd 1.0.0
docker build -t science-api:1.0.0 .
```

For a multi-arch build use buildx with `--platform` and `--push`:

```bash
cd 1.0.0
docker buildx build --platform linux/amd64,linux/arm64 \
    -t dnalinux/science-api:1.0.0 --push .
```

## Running a skill

Every script takes its own arguments; the upstream `SKILL.md` for each skill documents them. The general form is:

```bash
docker run --rm -v $(pwd):/ftmp -w /ftmp dnalinux/science-api:1.0.0 \
    python /skills/<skill_name>/scripts/<script>.py <args>
```

A worked example, searching UniProt and writing the result into the working directory:

```bash
docker run --rm -v $(pwd):/ftmp -w /ftmp dnalinux/science-api:1.0.0 \
    python /skills/uniprot_database/scripts/uniprot_tools.py \
    search "insulin" --limit 2 --format json > uniprot.json
```

The image also ships a small helper. `science-api list` prints the bundled skills, and `science-api <skill> <script> [args]` runs a script:

```bash
docker run --rm dnalinux/science-api:1.0.0 science-api list
docker run --rm dnalinux/science-api:1.0.0 science-api uniprot_database
docker run --rm -v $(pwd):/ftmp -w /ftmp dnalinux/science-api:1.0.0 \
    science-api uniprot_database uniprot_tools.py search "insulin" --limit 2
```

## Credentials

These skills talk to public services, so most calls need no credentials at all. Some services ask for an API key or an identifying email, and the scripts read them from the environment:

| Variable | Used by |
|---|---|
| `NCBI_API_KEY` | `clinvar_database`, `dbsnp_database`, `ncbi_sequence_fetch`, `pubmed_database` |
| `USER_EMAIL`, `NCBI_TOOL` | `ncbi_sequence_fetch`, `protein_sequence_similarity_search`, `pubmed_database` |
| `NCBI_EMAIL` | NCBI policy requires an identifying email for Entrez calls |
| `FDA_API_KEY` | `openfda_database` |
| `OPENALEX_API_KEY` | `literature_search_openalex` |

Pass them with `--env-file` or `-e`:

```bash
docker run --rm --env-file "$HOME/.env" -v $(pwd):/ftmp -w /ftmp \
    dnalinux/science-api:1.0.0 python /skills/pubmed_database/scripts/pubmed_api.py ...
```

The scripts that use `python-dotenv` load `~/.env`. The image sets `HOME=/ftmp`, so with the standard `-v $(pwd):/ftmp` mount that resolves to the `.env` file in the working directory. A missing `.env` is not an error — `python-dotenv` silently does nothing, and `--env-file` works regardless.

Note that `NCBI_API_KEY` is not optional in practice: `pubmed_api.py` raises the request rate from 3/s to 10/s when it is set, and NCBI asks for a tool name and email on every request.

## Network access

All 32 skills make outbound HTTPS calls, so the container needs internet access. Default Docker networking is fine — do **not** pass `--network=none`.

The services span around 30 distinct hosts, including `rest.uniprot.org`, `rest.ensembl.org`, `eutils.ncbi.nlm.nih.gov`, `www.ebi.ac.uk`, `www.proteinatlas.org`, `gnomad.broadinstitute.org`, `gtexportal.org`, `api.openalex.org`, `search.rcsb.org`, `reactome.org`, `api.biorxiv.org`, `export.arxiv.org`, `platform-docs.opentargets.org`, `www.encodeproject.org` and `screen-v2.wenglab.org`.

The `polite-http` client applies per-host rate limiting and retries on HTTP 429 and 5xx, honouring `Retry-After`. Its cross-process lock file is written under `/tmp`, so it does not need a writable home directory.

## Companion containers

A few skills mention optional local tools in their upstream documentation. None of them are required, and the scripts never invoke a subprocess — these are alternatives, not dependencies:

- `dnalinux/bedtools` — for interval intersection in `encode_ccres_database` and `unibind_database`
- `dnalinux/clustalo` — as a local alternative to the EBI web service in `protein_sequence_msa`
- `dnalinux/interproscan` — as a local alternative to the REST client in `interpro_database`
- `dnalinux/samtools`, `dnalinux/bedgraphtobigwig`, `dnalinux/jbrowse2` — for materializing and viewing tracks produced by `ucsc_conservation_and_tfbs`

## Smoke test

```bash
docker run --rm dnalinux/science-api:1.0.0 science-api list
docker run --rm dnalinux/science-api:1.0.0 \
    python -c "import polite_http, dotenv, jmespath; print('deps ok')"
docker run --rm dnalinux/science-api:1.0.0 sh -c \
    'echo "{\"results\":[{\"name\":\"A\"}]}" | jp "results[].name"'
```

A live call that reaches an external API:

```bash
docker run --rm -v $(pwd):/ftmp -w /ftmp dnalinux/science-api:1.0.0 \
    python /skills/uniprot_database/scripts/uniprot_tools.py \
    search "insulin" --limit 1 --format json | head -20
```

## License

The upstream science-skills are published by Google LLC under the Apache License 2.0. The upstream `LICENSE` and `SKILL_LICENSES.md` — the table of per-service terms of use — are installed at `/opt/science-skills/` in the image.

The upstream skills ask the agent to notify the user about a service's terms before using it. Two clients enforce this in their own output and the notice travels with the data: ChEMBL returns a `_license_notice` field stating that the user **must** be told the data comes from ChEMBL, and openFDA returns a similar `_license_notice` pointing at its licensing terms. The image does not add or enforce any further notification mechanism; the per-service terms are documented in the Tonina skills that use each client.
