FROM debian:trixie-slim
LABEL software="single-cell-rna-qc" \
    maintainer="Sebastian Bassi <sebastian@toyoko.io>" \
    base_image="debian:trixie-slim" \
    container="single-cell-rna-qc" \
    about.summary="Single-cell RNA-seq quality control with scanpy" \
    about.home="https://github.com/DNALinux/OmicsContainers/tree/main/containers/single-cell-rna-qc" \
    software.version="1.0.0" \
    upstream.version="1.0.0" \
    version="1.0.0" \
    about.copyright="Anthropic and scverse contributors" \
    about.license="Apache-2.0" \
    about.license_file="/usr/share/doc/single-cell-rna-qc/LICENSE.txt" \
    about.tags="single-cell,scRNA-seq,QC,scanpy,scverse"

USER root
ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        build-essential \
        python3-dev \
        python3-pip \
        python3-venv \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* /tmp/*

RUN python3 -m venv /opt/scrna-qc \
    && /opt/scrna-qc/bin/pip install --no-cache-dir --upgrade pip setuptools wheel \
    && /opt/scrna-qc/bin/pip install --no-cache-dir \
        anndata==0.10.9 \
        h5py==3.12.1 \
        matplotlib==3.9.2 \
        numpy==1.26.4 \
        scanpy==1.10.4 \
        scipy==1.14.1 \
        seaborn==0.13.2

ENV PATH="/opt/scrna-qc/bin:${PATH}"

WORKDIR /opt/single-cell-rna-qc
COPY scripts/qc_analysis.py /opt/single-cell-rna-qc/qc_analysis.py
COPY scripts/qc_core.py /opt/single-cell-rna-qc/qc_core.py
COPY scripts/qc_plotting.py /opt/single-cell-rna-qc/qc_plotting.py
RUN chmod +x /opt/single-cell-rna-qc/qc_analysis.py

WORKDIR /data

ENTRYPOINT ["python3", "/opt/single-cell-rna-qc/qc_analysis.py"]
CMD ["--help"]
