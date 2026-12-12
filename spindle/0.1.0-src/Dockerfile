# syntax=docker/dockerfile:1
#
# Spindle is a genome browser written in Rust and compiled to WebAssembly. It
# is a client-side web application: the Rust code answers JSON queries and all
# rendering happens in the browser, so the image serves the browser UI and a
# directory of genomic data that the browser fetches over HTTP with Range
# requests.
#
# The upstream release tarball is fetched and checksum-verified, the WASM
# bundle is built with the toolchain versions the upstream build pins (Rust
# 1.88 or later, wasm-bindgen 0.2.130), and the runtime stage contains only
# nginx and the built assets.
#
# Two upstream details matter for the build:
#
#   - The bundler rejects output containing /usr/local/, /Users/<name>/ or
#     /home/<name>/. The official Rust image puts CARGO_HOME at
#     /usr/local/cargo and the crate paths end up in the panic-location
#     strings of the compiled module, so CARGO_HOME is relocated and the
#     path prefixes are remapped.
#
#   - wasm-bindgen-cli is pinned to the wasm-bindgen version in Cargo.lock
#     and must match it exactly, so the prebuilt release binary is used
#     rather than compiling it from crates.io. Note that upstream publishes
#     no x86_64 gnu build for 0.2.130, so the musl one is used there; it is
#     static and runs fine on glibc.
#
#   docker run --rm -p 8080:8080 -v $(pwd):/data:ro dnalinux/spindle:0.1.0-src
#   Then open http://localhost:8080/ and point a track at
#   http://localhost:8080/data/sample.bam

FROM debian:trixie-slim AS source

ARG SPINDLE_VERSION=0.1.0
ARG SPINDLE_SHA256=3012481693e0452a66f9d0accc4485b8a0ae64633310e4cd377a0e2f678e6f4b

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /src
RUN curl -fsSL -o spindle.tar.gz \
        "https://github.com/google/spindle/archive/refs/tags/v${SPINDLE_VERSION}.tar.gz" && \
    echo "${SPINDLE_SHA256}  spindle.tar.gz" | sha256sum -c - && \
    tar -xzf spindle.tar.gz --strip-components=1 && \
    rm -f spindle.tar.gz

# ---- Stage 2: build the WebAssembly bundle ----
FROM rust:1.90-slim-trixie AS builder

ARG WASM_BINDGEN_VERSION=0.2.130
ARG WASM_BINDGEN_SHA256_X86_64=9687f3bb551b9f66f37ed32a40d7913a00f7962db653054e56857bc306c3227f
ARG WASM_BINDGEN_SHA256_AARCH64=cc8dd8e90aa9111758168d30c63a14b7f0276997d9d60d3e160a1fb5e7d3b919

# CARGO_HOME is relocated off /usr/local so the crate paths do not end up in
# the compiled module; the bundler rejects them if they do.
ENV CARGO_HOME=/build/.cargo
ENV RUSTUP_HOME=/usr/local/rustup

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        python3 \
    && rm -rf /var/lib/apt/lists/*

RUN rustup target add wasm32-unknown-unknown && \
    rustup default 1.90.0

WORKDIR /build
COPY --from=source /src /build

# The prebuilt wasm-bindgen CLI, verified against the upstream checksum for
# the build architecture.
RUN set -eux; \
    case "$(uname -m)" in \
      x86_64) \
        asset="wasm-bindgen-${WASM_BINDGEN_VERSION}-x86_64-unknown-linux-musl.tar.gz"; \
        sha="${WASM_BINDGEN_SHA256_X86_64}" ;; \
      aarch64) \
        asset="wasm-bindgen-${WASM_BINDGEN_VERSION}-aarch64-unknown-linux-gnu.tar.gz"; \
        sha="${WASM_BINDGEN_SHA256_AARCH64}" ;; \
      *) echo "Unsupported architecture: $(uname -m)" >&2; exit 1 ;; \
    esac; \
    curl -fsSL -o /tmp/wb.tar.gz \
      "https://github.com/rustwasm/wasm-bindgen/releases/download/${WASM_BINDGEN_VERSION}/${asset}"; \
    echo "${sha}  /tmp/wb.tar.gz" | sha256sum -c -; \
    mkdir -p /tmp/wb; tar -xzf /tmp/wb.tar.gz -C /tmp/wb --strip-components=1; \
    install -m 0755 /tmp/wb/wasm-bindgen /usr/local/bin/wasm-bindgen

RUN export RUSTFLAGS="--remap-path-prefix=/build=. --remap-path-prefix=/build/.cargo=~"; \
    ./build_wasm.sh

# ---- Stage 3: runtime ----
FROM debian:trixie-slim

ARG SPINDLE_VERSION=0.1.0

LABEL software="spindle" \
    base_image="debian:trixie-slim" \
    container="spindle" \
    about.summary="Standalone Rust and WebAssembly genome browser; serves the browser UI and a directory of genomic data" \
    about.home="https://github.com/google/spindle" \
    software.version="0.1.0-src" \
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

COPY --from=source /src/LICENSE /usr/share/spindle/LICENSE
COPY --from=builder /build/spindle_standalone.html /usr/share/spindle/spindle_standalone.html
COPY --from=builder /build/static/third_party_notices.txt /usr/share/spindle/third_party_notices.txt
COPY --from=builder /build/static/ /usr/share/spindle/static/

COPY nginx.conf /etc/nginx/nginx.conf

RUN chown -R dnalinux:dnalinux /usr/share/spindle /data

USER dnalinux

EXPOSE 8080

WORKDIR /usr/share/spindle

CMD ["nginx", "-g", "daemon off;"]

# Usage example:
# docker run --rm -p 8080:8080 -v $(pwd):/data:ro dnalinux/spindle:0.1.0-src
# Then open http://localhost:8080/ and point a track at
# http://localhost:8080/data/sample.bam
