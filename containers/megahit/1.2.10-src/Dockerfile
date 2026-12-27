# syntax=docker/dockerfile:1
# Based on the upstream Dockerfile:
# https://github.com/voutcn/megahit/blob/1.2.10/Dockerfile
# Differences: builds from the 1.2.10 release tarball on debian:trixie-slim
# instead of ubuntu:18.04 and uses a multi-stage build to keep the compiler
# out of the final image.
#
# MEGAHIT 1.2.10 includes non-x86_64 support and the Python 3 shebang, so the
# image builds for both linux/amd64 and linux/arm64.

FROM debian:trixie-slim AS builder

ARG MEGAHIT_VERSION=1.2.10

RUN apt-get update && apt-get install -y --no-install-recommends \
        build-essential \
        ca-certificates \
        cmake \
        wget \
        zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /build
RUN wget -nv -O megahit.tar.gz \
        https://github.com/voutcn/megahit/archive/refs/tags/${MEGAHIT_VERSION}.tar.gz \
    && tar -xzf megahit.tar.gz

WORKDIR /build/megahit-${MEGAHIT_VERSION}

RUN mkdir build \
    && cd build \
    && cmake -DCMAKE_BUILD_TYPE=Release .. \
    && make -j"$(nproc)" \
    && make install DESTDIR=/opt/megahit

FROM debian:trixie-slim

ARG MEGAHIT_VERSION=1.2.10

LABEL software="megahit" \
    base_image="debian:trixie-slim" \
    container="megahit" \
    about.summary="Ultra-fast and memory-efficient NGS assembler for metagenomes and single genomes" \
    about.home="https://github.com/voutcn/megahit" \
    software.version="1.2.10-src" \
    upstream.version="1.2.10" \
    version="1" \
    about.copyright="2014-2015 The University of Hong Kong & L3 Bioinformatics Limited" \
    about.license="GPL-3.0" \
    maintainer="Sebastian Bassi <sebastian@toyoko.io>" \
    about.tags="assembly,metagenomics,genomics"

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
        bzip2 \
        gzip \
        libgomp1 \
        python3 \
        zlib1g \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/megahit/usr/local/ /usr/local/

WORKDIR /data

ENTRYPOINT ["megahit"]
CMD ["--help"]

# Usage examples:
# docker run --rm -v $(pwd):/data dnalinux/megahit:1.2.10-src \
#     -1 /data/reads_1.fq.gz -2 /data/reads_2.fq.gz -t 8 -o /data/megahit_out
#
# Single-end reads:
# docker run --rm -v $(pwd):/data dnalinux/megahit:1.2.10-src \
#     -r /data/reads.fq.gz -t 8 -o /data/megahit_out
