FROM debian:sid-slim

LABEL    software="diamond" \
    base_image="debian:sid-slim" \
    about.summary="Accelerated BLAST compatible local sequence aligner." \
    about.home="https://github.com/bbuchfink/diamond" \
    about.documentation="http://www.diamondsearch.org" \
    software.version="2.2.9" \
    upstream.version="2.2.9" \
    about.copyright="Benjamin Buchfink" \
    about.license="GPL 3.0" \
    maintainer="Sebastian Bassi <sebastian@toyoko.io>" \
    about.tags=""

USER root
ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends wget ca-certificates && \
    rm -rf /var/lib/apt/lists/*

RUN if [ "$(uname -m)" = x86_64 ]; then \
        url=https://github.com/bbuchfink/diamond/releases/download/v2.2.9/diamond-linux64.tar.gz; \
    elif [ "$(uname -m)" = aarch64 ]; then \
        url=https://github.com/bbuchfink/diamond/releases/download/v2.2.9/diamond-linux-arm64.tar.gz; \
    else \
        echo "Architecture $(uname -m) is not supported" >&2; exit 1; \
    fi && \
    wget "$url" -O /tmp/diamond.tar.gz && \
    tar xvfz /tmp/diamond.tar.gz -C /usr/local/bin && \
    rm /tmp/diamond.tar.gz && \
    chmod +x /usr/local/bin/diamond

# Run with: diamond <command> ...
