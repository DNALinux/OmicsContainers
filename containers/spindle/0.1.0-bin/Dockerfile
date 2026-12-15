# syntax=docker/dockerfile:1
#
# Spindle is a genome browser written in Rust and compiled to WebAssembly. It
# is a client-side web application: the Rust code answers JSON queries and all
# rendering happens in the browser, so the image serves the browser UI and a
# directory of genomic data that the browser fetches over HTTP with Range
# requests.
#
# This variant uses the standalone bundle published with the upstream release
# instead of rebuilding it, so the image needs no Rust toolchain and builds in
# seconds. The download is verified against the checksum published by upstream
# as well as against the pinned digest.
#
#   docker run --rm -p 8080:8080 -v $(pwd):/data:ro dnalinux/spindle:0.1.0-bin
#   Then open http://localhost:8080/ and point a track at
#   http://localhost:8080/data/sample.bam

FROM debian:trixie-slim AS fetch

ARG SPINDLE_VERSION=0.1.0
ARG SPINDLE_SHA256=992b6a0cddbcdb636ef3b72c2b4da18a8870ea82eb15dfe8c2c5749b6a36f59a
ARG LICENSE_SHA256=cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30
ARG NOTICES_SHA256=5698e5936a1037512e72a148bb601382c83f7cf414f7e6ed459cc42782cf855f

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
    && rm -rf /var/lib/apt/lists/*

RUN curl -fsSL -o /tmp/spindle_standalone.html \
        "https://github.com/google/spindle/releases/download/v${SPINDLE_VERSION}/spindle_standalone.html" && \
    echo "${SPINDLE_SHA256}  /tmp/spindle_standalone.html" | sha256sum -c - && \
    curl -fsSL -o /tmp/spindle_standalone.html.sha256 \
        "https://github.com/google/spindle/releases/download/v${SPINDLE_VERSION}/spindle_standalone.html.sha256" && \
    cd /tmp && sha256sum -c spindle_standalone.html.sha256

RUN curl -fsSL -o /tmp/LICENSE \
        "https://raw.githubusercontent.com/google/spindle/v${SPINDLE_VERSION}/LICENSE" && \
    echo "${LICENSE_SHA256}  /tmp/LICENSE" | sha256sum -c -

RUN curl -fsSL -o /tmp/third_party_notices.txt \
        "https://raw.githubusercontent.com/google/spindle/v${SPINDLE_VERSION}/third_party/THIRD_PARTY_NOTICES.txt" && \
    echo "${NOTICES_SHA256}  /tmp/third_party_notices.txt" | sha256sum -c -

# ---- Runtime ----
FROM debian:trixie-slim

ARG SPINDLE_VERSION=0.1.0

LABEL software="spindle" \
    base_image="debian:trixie-slim" \
    container="spindle" \
    about.summary="Standalone Rust and WebAssembly genome browser; serves the browser UI and a directory of genomic data" \
    about.home="https://github.com/google/spindle" \
    software.version="0.1.0-bin" \
    upstream.version="0.1.0" \
    version="1" \
    about.copyright="Google LLC" \
    about.license="Apache-2.0" \
    about.license_file="/usr/share/spindle/LICENSE" \
    maintainer="Sebastian Bassi <sebastian@toyoko.io>" \
    about.tags="genomics,browser,webassembly,bam,vcf,bigwig"

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        nginx \
    && rm -rf /var/lib/apt/lists/* && \
    rm -f /etc/nginx/sites-enabled/default && \
    useradd --create-home --shell /bin/bash dnalinux && \
    mkdir -p /usr/share/spindle /data

COPY --from=fetch /tmp/spindle_standalone.html /usr/share/spindle/spindle_standalone.html
COPY --from=fetch /tmp/LICENSE /usr/share/spindle/LICENSE
COPY --from=fetch /tmp/third_party_notices.txt /usr/share/spindle/third_party_notices.txt

COPY nginx.conf /etc/nginx/nginx.conf

RUN chown -R dnalinux:dnalinux /usr/share/spindle /data

USER dnalinux

EXPOSE 8080

WORKDIR /usr/share/spindle

CMD ["nginx", "-g", "daemon off;"]

# Usage example:
# docker run --rm -p 8080:8080 -v $(pwd):/data:ro dnalinux/spindle:0.1.0-bin
# Then open http://localhost:8080/ and point a track at
# http://localhost:8080/data/sample.bam
