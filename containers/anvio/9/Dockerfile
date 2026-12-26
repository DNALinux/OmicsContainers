FROM debian:trixie-slim

LABEL software="Anvio" \
    base_image="debian:trixie-slim" \
    container="anvio" \
    about.summary="An analysis and visualization platform for 'omics data" \
    about.home="https://github.com/merenlab/anvio" \
    software.version="9" \
    upstream.version="9" \
    version="1" \
    about.copyright="The Anvi'o Development Team" \
    about.license="GPL-3.0-or-later" \
    about.tags="metagenomics,pangenomics,phylogenomics,visualization" \
    maintainer="Sebastian Bassi <sebastian@toyoko.io>"

ARG ANVIO_VERSION=9

ENV DEBIAN_FRONTEND=noninteractive
ENV PATH="/root/miniconda3/bin:${PATH}"

RUN apt-get update && \
    apt-get install -y --no-install-recommends wget ca-certificates bzip2 && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

RUN if [ "$(uname -m)" = x86_64 ] ; then arch=x86_64; \
    elif [ "$(uname -m)" = aarch64 ] ; then arch=aarch64; \
    else echo "Architecture $(uname -m) is not supported" >&2; exit 1; \
    fi && \
    wget -q https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-${arch}.sh -O /tmp/miniconda.sh && \
    bash /tmp/miniconda.sh -b -p /root/miniconda3 && \
    rm -f /tmp/miniconda.sh

ADD anvio9.yaml /tmp/anvio9.yaml

RUN conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main && \
    conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r && \
    conda config --set channel_priority flexible && \
    conda env create -f /tmp/anvio9.yaml && \
    conda clean --all --yes && \
    rm -f /tmp/anvio9.yaml

RUN apt-get update && \
    apt-get install -y --no-install-recommends build-essential && \
    wget -q https://github.com/merenlab/anvio/releases/download/v${ANVIO_VERSION}/anvio-${ANVIO_VERSION}.tar.gz -O /tmp/anvio-${ANVIO_VERSION}.tar.gz && \
    conda run --no-capture-output -n anvio-9 pip install --no-cache-dir /tmp/anvio-${ANVIO_VERSION}.tar.gz && \
    rm -f /tmp/anvio-${ANVIO_VERSION}.tar.gz && \
    apt-get purge -y --auto-remove build-essential && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

RUN conda init bash

WORKDIR /data

CMD ["/bin/bash"]

ENTRYPOINT ["conda", "run", "--no-capture-output", "-n", "anvio-9"]

# Smoke test:
# docker run -it --rm dnalinux/anvio:9 anvi-interactive --version
# docker run -it --rm dnalinux/anvio:9 anvi-self-test --suite mini --no-interactive
