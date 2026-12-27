FROM debian:trixie-slim

LABEL    software="phylip" \
    maintainer="Sebastian Bassi <sebastian@toyoko.io>" \
    base_image="debian:trixie-slim" \
    container="phylip" \
    about.summary="package of programs for inferring phylogenies" \
    about.home="https://phylipweb.github.io/phylip/" \
    software.version="3.698-src" \
    upstream.version="3.698" \
    version="1" \
    extra.identifiers.biotools="phylip" \
    about.copyright="1980-2026 Joe Felsenstein <joe@gs.washington.edu>" \
    about.license="BSD-2-clause" \
    about.tags="field::biology, field::biology:bioinformatics, implemented-in::c,:commandline, role::program, scope::utility, use::analysing,:comparing, works-with-format::plaintext, works-with::TODO"

USER root
ENV DEBIAN_FRONTEND noninteractive
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        build-essential \
        ca-certificates \
        unzip \
        wget && \
    wget -q https://phylipweb.github.io/phylip/download/phylip-3.698.zip -O /tmp/phylip.zip && \
    unzip -q /tmp/phylip.zip -d /tmp && \
    cd /tmp/phylip-3.698/src && \
    cp Makefile.unx Makefile && \
    make CFLAGS="-fcommon -O2 -DUNX" install && \
    mkdir -p /usr/local/bin && \
    find /tmp/phylip-3.698/exe -maxdepth 1 -type f -executable \
        ! -name '*.exe' ! -name '*.dll' ! -name '*.jar' \
        -exec cp {} /usr/local/bin/ \; && \
    printf '%s\n' '#!/bin/sh' \
        'if [ $# -lt 1 ]; then echo "Usage: phylip program [arguments]" >&2; exit 1; fi' \
        'program=$1; shift' \
        'exec "$program" "$@"' > /usr/local/bin/phylip && \
    chmod 755 /usr/local/bin/phylip && \
    rm -rf /tmp/phylip.zip /tmp/phylip-3.698 && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
