# Build a self-contained conda environment from the funannotate v1.9.1
# environment.yml and install the funannotate release source tarball into it.
FROM condaforge/miniforge3:latest AS build

ARG FUNANNOTATE_VERSION=1.9.1
ARG FUNANNOTATE_SHA256=7f1983e5e73848479fd562f2e205729c3a7c4da32c13ca0342ec48c07d34415e

ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        file \
        git \
        libgomp1 \
        libsqlite3-0 \
        procps \
        unzip \
        wget \
    && rm -rf /var/lib/apt/lists/*

COPY environment.yml /tmp/environment.yml
RUN conda env create -p /venv -f /tmp/environment.yml && \
    conda clean --all --yes && \
    rm -f /tmp/environment.yml

ENV CONDA_PREFIX=/venv \
    PATH="/venv/bin:${PATH}"

# Get the funannotate release source and the build scripts for the external
# tools (Trinity, EVidenceModeler, PASA, bowtie2, table2asn) from the v1.9.1 tag.
WORKDIR /tmp/funannotate-build
RUN curl -fsSL -o funannotate-${FUNANNOTATE_VERSION}.tar.gz \
        "https://github.com/nextgenusfs/funannotate/releases/download/v${FUNANNOTATE_VERSION}/funannotate-${FUNANNOTATE_VERSION}.tar.gz" && \
    echo "${FUNANNOTATE_SHA256}  funannotate-${FUNANNOTATE_VERSION}.tar.gz" | sha256sum -c - && \
    mkdir -p install_scripts && \
    for script in pixi_install_bowtie2.sh pixi_install_trinity.sh pixi_install_evm.sh pixi_install_pasa.sh install_table2asn.sh; do \
        curl -fsSL -o "install_scripts/${script}" \
            "https://raw.githubusercontent.com/nextgenusfs/funannotate/v${FUNANNOTATE_VERSION}/install_scripts/${script}" || exit 1; \
    done

RUN bash install_scripts/pixi_install_bowtie2.sh
RUN bash install_scripts/pixi_install_trinity.sh
RUN bash install_scripts/pixi_install_evm.sh
RUN bash install_scripts/pixi_install_pasa.sh
RUN bash install_scripts/install_table2asn.sh

RUN /venv/bin/pip install --no-cache-dir --no-deps "/tmp/funannotate-build/funannotate-${FUNANNOTATE_VERSION}.tar.gz" && \
    rm -f "/tmp/funannotate-build/funannotate-${FUNANNOTATE_VERSION}.tar.gz"

RUN funannotate --version && \
    /venv/bin/python3 -c "import funannotate.library, funannotate.predict, funannotate.train, funannotate.annotate, funannotate.compare"

# Runtime stage: keep the conda environment at the same /venv path so all
# absolute paths in the environment and built tools remain valid.
FROM debian:trixie-slim

LABEL base_image="debian:trixie-slim" \
    container="funannotate" \
    software="funannotate" \
    software.version="1.9.1-src" \
    upstream.version="1.9.1" \
    version="1" \
    about.summary="Eukaryotic genome prediction, annotation and comparison pipeline" \
    about.home="https://github.com/nextgenusfs/funannotate" \
    about.copyright="Jon Palmer and funannotate contributors" \
    about.license="BSD-2-Clause" \
    about.license_file="https://github.com/nextgenusfs/funannotate/blob/v1.9.1/LICENSE.md" \
    maintainer="Sebastian Bassi <sebastian@toyoko.io>" \
    about.tags="genome-annotation,eukaryotes,fungi,genomics"

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        default-mysql-client \
        libgl1 \
        libsqlite3-0 \
        libssl3t64 \
        locales \
        locales-all \
        mariadb-server \
        perl \
        procps \
        rsync \
    && rm -rf /var/lib/apt/lists/*

COPY --from=build /venv /venv

COPY gmes.tar.gz /root
RUN cd /root && \
    tar xfz gmes.tar.gz && \
    rm gmes.tar.gz && \
    ln -s /ftmp/gm_key /root/.gm_key && \
    ln -sf /venv/bin/fasta36 /venv/bin/fasta && \
    if [ -x /venv/bin/snap-hmm ]; then ln -sf /venv/bin/snap-hmm /venv/bin/snap; fi

ENV PATH="/venv/bin:/venv/opt/pasa/bin:${PATH}" \
    AUGUSTUS_CONFIG_PATH="/venv/config" \
    AUGUSTUS_SCRIPTS_PATH="/venv/bin" \
    AUGUSTUS_BIN_PATH="/venv/bin" \
    EVM_HOME="/venv/opt/evm" \
    PASAHOME="/venv/opt/pasa/src" \
    TRINITYHOME="/venv/opt/trinityrnaseq" \
    TRINITY_HOME="/venv/opt/trinityrnaseq" \
    QUARRY_PATH="/venv/opt/codingquarry-2.0/QuarryFiles" \
    ZOE="/venv/share/snap" \
    USER="root" \
    FUNANNOTATE_DB="/opt/databases/funannotate_db" \
    EGGNOG_DATA_DIR="/opt/databases/eggnog_db" \
    LD_LIBRARY_PATH="/venv/lib" \
    PERL5LIB="/venv/opt/pasa/src/SAMPLE_HOOKS:/venv/opt/pasa/src/PerlLib" \
    FUNANNOTATE_EVM_ENGINE="rust" \
    GENEMARK_PATH="/root/gmes" \
    LANG="C.UTF-8" \
    LC_ALL="C.UTF-8" \
    LANGUAGE="en_US:en"

RUN mkdir -p "${FUNANNOTATE_DB}" "${EGGNOG_DATA_DIR}"

WORKDIR /data

CMD ["funannotate", "--help"]
