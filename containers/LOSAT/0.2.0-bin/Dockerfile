FROM debian:trixie-slim

LABEL software="LOSAT" \
    base_image="debian:trixie-slim" \
    container="LOSAT" \
    about.summary="LOSAT: A miniaturized reimplementation of NCBI BLAST algorithm" \
    about.home="https://github.com/satoshikawato/LOSAT" \
    software.version="0.2.0-bin" \
    upstream.version="0.2.0" \
    version="1" \
    about.copyright="Satoshi Kawato" \
    about.license="MIT" \
    about.license_file="/usr/local/share/doc/losat/LICENSE" \
    maintainer="Sebastian Bassi <sebastian@toyoko.io>" \
    about.tags="blast,sequence-alignment,local-alignment,rust,sequence-search"

ARG losat_version=0.2.0
ARG losat_x86_64_sha256=b64660bd861a9a8476fd6f84dcdd1e4f850fddf696c6a1412d62170f19c8092f
ARG losat_aarch64_sha256=f25a277774777e6e6d0b043aa2714f6561b7eb237769f2a5120d7ce35001816f

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
    && apt-get clean && \
    rm -rf /var/lib/apt/lists/* /tmp/* && \
    useradd --create-home --shell /bin/bash dnalinux

RUN set -eux; \
    arch="$(uname -m)"; \
    case "$arch" in \
        x86_64) target="x86_64-unknown-linux-gnu"; sha256="${losat_x86_64_sha256}" ;; \
        aarch64) target="aarch64-unknown-linux-gnu"; sha256="${losat_aarch64_sha256}" ;; \
        *) echo "Architecture ${arch} is not supported" >&2; exit 1 ;; \
    esac; \
    archive="LOSAT-${losat_version}-${target}.tar.gz"; \
    curl -fsSL "https://github.com/satoshikawato/LOSAT/releases/download/v${losat_version}/${archive}" -o "/tmp/${archive}"; \
    echo "${sha256}  /tmp/${archive}" | sha256sum -c -; \
    tar -xzf "/tmp/${archive}" -C /tmp; \
    dir="/tmp/LOSAT-${losat_version}-${target}"; \
    install -m 0755 "${dir}/losat" /usr/local/bin/losat; \
    mkdir -p /usr/local/share/doc/losat; \
    install -m 0644 "${dir}/LICENSE" "${dir}/THIRD_PARTY_NOTICES" "${dir}/THIRD_PARTY_LICENSES" "${dir}/README.md" /usr/local/share/doc/losat/; \
    rm -rf /tmp/LOSAT-*; \
    losat --version; \
    losat --install-shims /usr/local/bin

USER dnalinux
WORKDIR /home/dnalinux

CMD ["/bin/bash"]

# Usage examples:
# docker run -it --rm dnalinux/losat:0.2.0-bin losat --version
# docker run -it --rm -v $(pwd):/home/dnalinux dnalinux/losat:0.2.0-bin \
#     losat blastn -query query.fna -subject subject.fna -outfmt 6
