FROM debian:trixie-slim

LABEL    software="samclip" \
    maintainer="Sebastian Bassi <sebastian@toyoko.io>" \
    base_image="debian:trixie-slim" \
    container="samclip" \
    about.summary="Filter SAM file for soft and hard clipped alignments" \
    about.home="https://github.com/tseemann/samclip" \
    software.version="1.0.0" \
    upstream.version="1.0.0" \
    version="1.0.0" \
    about.copyright="Torsten Seemann" \
    about.license="GPL-3.0-only" \
    about.license_file="/usr/share/doc/samclip/LICENSE" \
    extra.binaries="/usr/local/bin/samclip" \
    about.tags="field::biology, field::biology:bioinformatics, implemented-in::perl, interface::commandline, role::program, use::filtering, works-with::biological-sequence"

USER root
ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        perl \
    && curl -fsSL -o /usr/local/bin/samclip \
        https://raw.githubusercontent.com/tseemann/samclip/v1.0.0/samclip \
    && echo "f19a30fb7e1796c3f4c8b70c5ff729132f89a77a09e346d73033248e3236e4e8  /usr/local/bin/samclip" \
        | sha256sum -c - \
    && chmod 0755 /usr/local/bin/samclip \
    && mkdir -p /usr/share/doc/samclip \
    && curl -fsSL -o /usr/share/doc/samclip/LICENSE \
        https://raw.githubusercontent.com/tseemann/samclip/v1.0.0/LICENSE \
    && echo "8ceb4b9ee5adedde47b31e975c1d90c73ad27b6b165a1dcd80c7c545eb65b903  /usr/share/doc/samclip/LICENSE" \
        | sha256sum -c - \
    && samclip --version \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* /tmp/* \
    && useradd --create-home --shell /bin/bash dnalinux

USER dnalinux
WORKDIR /home/dnalinux

CMD ["/bin/bash"]
