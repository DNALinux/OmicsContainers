FROM debian:trixie-slim

LABEL    software="gatk" \
    software.version="4.7.0.0" \
    upstream.version="4.7.0.0" \
    maintainer="Sebastian Bassi <sebastian@toyoko.io>"

ARG software_version=4.7.0.0

USER root
ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        default-jre-headless \
        python3 \
        unzip \
        wget && \
    wget -q -O /tmp/gatk.zip \
        https://github.com/broadinstitute/gatk/releases/download/${software_version}/gatk-${software_version}.zip && \
    unzip -q /tmp/gatk.zip -d /opt && \
    rm -f /tmp/gatk.zip && \
    chmod +x /opt/gatk-${software_version}/gatk && \
    ln -s /opt/gatk-${software_version}/gatk /usr/local/bin/gatk && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

RUN ln -s /usr/bin/python3 /usr/local/bin/python

ENV PATH="/opt/gatk-${software_version}:${PATH}"

CMD ["/bin/sh"]
WORKDIR /data/
