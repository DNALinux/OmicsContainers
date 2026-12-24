# syntax=docker/dockerfile:1

# biosamples v2.0.0: reference corpus, format detector/validator, MCP server,
# web app/REST API and Claude skill for 106 bioinformatics file formats.
#
# Upstream release: https://github.com/DNALinux/biosamples/releases/tag/v2.0.0
# (release tag v2.0.0, commit f94a0c4774dde9d746bc6cb296feabb6bc45dda0).
#
# The upstream release archive is fetched from GitHub and SHA256-verified at
# build time. The image contains:
#
#   - the full corpus (106 format folders, 385 sample files) read-only at
#     /srv/biosamples/corpus
#   - the FastAPI web app + REST API and the MCP server, on port 8000
#     (/mcp is the streamable-HTTP MCP endpoint)
#   - the generated catalog at /srv/biosamples/catalog/catalog.json
#   - the Claude skill (SKILL.md + generated references for all 106 formats)
#     at /srv/biosamples/app/skill/biosamples
#   - a writable /work volume for uploaded files and exported fixtures
#
#   docker run --rm -p 8000:8000 -v "$PWD/work:/work" biosamples:2.0.0-src
#   # browse http://localhost:8000  ·  REST /api  ·  MCP /mcp
#
#   docker run -i --rm -v "$PWD/work:/work" biosamples:2.0.0-src mcp
#   docker run --rm -v "$PWD/work:/work" biosamples:2.0.0-src \
#       fixture fastq --out /work/fastq

FROM debian:trixie-slim AS source

ARG BIOSAMPLES_VERSION=2.0.0
ARG BIOSAMPLES_SHA256=3f9cbecc242c8d8ba2625de61014e43b57a5fd475b7631496f63071783a1238d

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /src
RUN curl -fsSL -o biosamples.tar.gz \
        "https://github.com/DNALinux/biosamples/archive/refs/tags/v${BIOSAMPLES_VERSION}.tar.gz" && \
    echo "${BIOSAMPLES_SHA256}  biosamples.tar.gz" | sha256sum -c - && \
    tar -xzf biosamples.tar.gz --strip-components=1 && \
    rm -f biosamples.tar.gz && \
    test -f app/pyproject.toml && \
    test -f app/catalog/catalog.json && \
    test -f app/skill/biosamples/SKILL.md && \
    test -d formats/fastq

FROM python:3.12-slim-trixie

ARG BIOSAMPLES_VERSION=2.0.0

LABEL software="biosamples" \
    base_image="python:3.12-slim-trixie" \
    container="biosamples" \
    about.summary="Reference corpus, detector, validator, MCP server, web app/REST API and Claude skill for 106 bioinformatics file formats" \
    about.home="https://github.com/DNALinux/biosamples" \
    software.version="2.0.0-src" \
    upstream.version="2.0.0" \
    version="1" \
    about.copyright="DNALinux" \
    about.license="MIT" \
    about.license_file="/usr/share/doc/biosamples/LICENSE" \
    maintainer="Sebastian Bassi <sebastian@toyoko.io>" \
    about.tags="bioinformatics,file-formats,mcp,web,agent-skill,data"

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    BIOSAMPLES_CORPUS=/srv/biosamples/corpus \
    BIOSAMPLES_CATALOG=/srv/biosamples/catalog/catalog.json \
    BIOSAMPLES_SKILL=/srv/biosamples/app/skill/biosamples \
    BIOSAMPLES_WORK=/work

WORKDIR /srv/biosamples

# Install the Python package from the release; h5py wheels include libhdf5.
COPY --from=source /src/app/pyproject.toml ./app/pyproject.toml
COPY --from=source /src/app/src ./app/src
RUN pip install --no-cache-dir ./app

# Corpus (read-only at runtime), application, skill, catalog metadata and license.
COPY --from=source /src/formats ./corpus
COPY --from=source /src/app ./app
COPY --from=source /src/README.md /src/CITATION.cff ./
COPY --from=source /src/LICENSE /usr/share/doc/biosamples/LICENSE

RUN mkdir -p /srv/biosamples/catalog /work \
    && biosamples build-catalog \
    && chmod -R a-w /srv/biosamples/corpus \
    && useradd --create-home --shell /usr/sbin/nologin biosamples \
    && chown -R biosamples:biosamples /work /srv/biosamples/catalog /srv/biosamples/app/skill

USER biosamples
WORKDIR /srv/biosamples

EXPOSE 8000
VOLUME ["/work"]
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/healthz', timeout=3)"

ENTRYPOINT ["biosamples"]
CMD ["serve", "--host", "0.0.0.0", "--port", "8000"]
