FROM debian:trixie-slim

LABEL version="1.25"
LABEL about.summary="generic indexer for TAB-delimited genome position files"
LABEL software="tabix"
LABEL software.version="1.25-src"
LABEL upstream.version="1.25"
LABEL maintainer="Sebastian Bassi <sebastian@toyoko.io>"
LABEL about.tags="Genomics"
LABEL about.home="https://www.htslib.org/doc/tabix.html"
LABEL about.license="GPL-3.0"
LABEL about.author=" Heng Li."

ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        build-essential \
        bzip2 \
        ca-certificates \
        libbz2-dev \
        libcurl4-openssl-dev \
        libdeflate-dev \
        liblzma-dev \
        libssl-dev \
        wget \
        zlib1g-dev && \
    wget -q https://github.com/samtools/htslib/releases/download/1.25/htslib-1.25.tar.bz2 && \
    tar -xjf htslib-1.25.tar.bz2 && \
    cd htslib-1.25 && \
    ./configure --prefix=/usr/local && \
    make -j"$(nproc)" && \
    make install && \
    cd .. && \
    rm -rf htslib-1.25 htslib-1.25.tar.bz2 && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
