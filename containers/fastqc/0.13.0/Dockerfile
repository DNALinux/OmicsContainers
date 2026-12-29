FROM debian:trixie-slim

LABEL    software="fastqc" \
    maintainer="Sebastian Bassi <sebastian@toyoko.io>" \
    base_image="debian:trixie-slim" \
    container="fastqc" \
    about.summary="quality control for high throughput sequence data" \
    about.home="http://www.bioinformatics.babraham.ac.uk/projects/fastqc/" \
    software.version="0.13.0" \
    upstream.version="0.13.0" \
    version="1" \
    extra.identifiers.biotools="fastqc" \
    about.copyright="Simon Andrews <simon.andrews@bbsrc.ac.uk>" \
    about.license="GPL-3.0+" \
    about.license_file="https://github.com/s-andrews/FastQC/blob/master/LICENSE.txt" \
    extra.binaries="/usr/local/bin/fastqc" \
    about.tags="interface::graphical, interface::x11, role::program"

USER root
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        default-jre-headless \
        fontconfig \
        fonts-dejavu-core \
        libharfbuzz0b \
        python3 \
        unzip \
        wget && \
    wget -q -O /tmp/fastqc.zip \
        https://github.com/s-andrews/FastQC/releases/download/v0.13.0/fastqc_v0.13.0.zip && \
    unzip -q /tmp/fastqc.zip -d /opt && \
    rm -f /tmp/fastqc.zip && \
    chmod +x /opt/FastQC/fastqc && \
    ln -s /opt/FastQC/fastqc /usr/local/bin/fastqc && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
