FROM debian:trixie-slim
LABEL software="single-cell-rna-qc" \
    maintainer="Sebastian Bassi <sebastian@toyoko.io>" \
    base_image="debian:trixie-slim" \
    container="single-cell-rna-qc" \
    about.summary="Single-cell RNA-seq quality control with scanpy" \
    about.home="https://github.com/DNALinux/OmicsContainers/tree/main/containers/single-cell-rna-qc" \
    software.version="1.0.1" \
    upstream.version="1.0.0" \
    version="1.0.1" \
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

# pandas must stay below 3: anndata 0.10.9 cannot save its default string type.
RUN python3 -m venv /opt/scrna-qc \
    && /opt/scrna-qc/bin/pip install --no-cache-dir --upgrade pip setuptools wheel \
    && /opt/scrna-qc/bin/pip install --no-cache-dir \
        anndata==0.10.9 \
        h5py==3.12.1 \
        matplotlib==3.9.2 \
        numpy==1.26.4 \
        pandas==2.2.3 \
        scanpy==1.10.4 \
        scipy==1.14.1 \
        seaborn==0.13.2

ENV PATH="/opt/scrna-qc/bin:${PATH}"

WORKDIR /opt/single-cell-rna-qc
COPY scripts/qc_analysis.py /opt/single-cell-rna-qc/qc_analysis.py
COPY scripts/qc_core.py /opt/single-cell-rna-qc/qc_core.py
COPY scripts/qc_plotting.py /opt/single-cell-rna-qc/qc_plotting.py
RUN chmod +x /opt/single-cell-rna-qc/qc_analysis.py

# Fail the build if .h5ad files cannot be saved and read back.
RUN python3 -c "import anndata as ad, numpy as np, pandas as pd, scanpy; \
a = ad.AnnData(np.ones((2, 2), dtype='float32'), obs=pd.DataFrame(index=['c1', 'c2']), var=pd.DataFrame(index=['g1', 'g2'])); \
a.write_h5ad('/tmp/check.h5ad'); \
assert list(ad.read_h5ad('/tmp/check.h5ad').obs_names) == ['c1', 'c2']" \
    && rm -rf /tmp/*

WORKDIR /data

ENTRYPOINT ["python3", "/opt/single-cell-rna-qc/qc_analysis.py"]
CMD ["--help"]
