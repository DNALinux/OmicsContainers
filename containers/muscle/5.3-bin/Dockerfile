FROM debian:trixie-slim

LABEL    software="muscle" \
    maintainer="Sebastian Bassi <sebastian@toyoko.io>" \
    container="muscle" \
    about.summary="Multiple alignment program of protein sequences" \
    about.home="http://www.drive5.com/muscle/" \
    software.version="5.3" \
    upstream.version="5.3" \
    version="1" \
    extra.identifiers.biotools="muscle" \
    about.copyright="Robert C. Edgar <muscle@drive5.com>" \
    about.license="PD-dedication" \
    extra.binaries="/usr/local/bin/muscle" \
    extra.identifiers.conda="muscle" \
    about.tags="biology::format:aln, biology::peptidic, field::biology,:biology:bioinformatics, implemented-in::c++,:commandline, role::program, scope::utility, use::comparing,:plaintext, works-with::TODO"

ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        bzip2 \
        ca-certificates \
        libgomp1 \
        libstdc++6 \
        wget && \
    if [ "$(uname -m)" = x86_64 ]; then \
        url=https://conda.anaconda.org/bioconda/linux-64/muscle-5.3-h9948957_3.tar.bz2; \
    elif [ "$(uname -m)" = aarch64 ]; then \
        url=https://conda.anaconda.org/bioconda/linux-aarch64/muscle-5.3-h163da20_3.tar.bz2; \
    else \
        echo "Architecture $(uname -m) is not supported" >&2; exit 1; \
    fi && \
    wget -q "$url" -O /tmp/muscle.tar.bz2 && \
    tar -xjf /tmp/muscle.tar.bz2 -C /tmp bin/muscle && \
    mv /tmp/bin/muscle /usr/local/bin/muscle && \
    rm -rf /tmp/bin /tmp/muscle.tar.bz2 && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
