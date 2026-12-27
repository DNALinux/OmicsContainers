FROM condaforge/miniforge3:latest

LABEL software="OpenMS" \
    base_image="condaforge/miniforge3:latest" \
    container="openms" \
    software.version="3.6.0" \
    upstream.version="3.6.0" \
    version="1" \
    about.summary="C++ libraries and tools for MS/MS data analysis" \
    about.home="https://www.openms.org/" \
    about.documentation="https://openms.readthedocs.io/" \
    about.license="BSD-3-Clause" \
    maintainer="Sebastian Bassi <sebastian@toyoko.io>" \
    about.tags="Proteomics"

USER root
ENV DEBIAN_FRONTEND=noninteractive

RUN conda install -y -n base -c conda-forge -c bioconda openms=3.6.0 && \
    conda clean --all --yes

ENV PATH="/opt/conda/bin:${PATH}"

WORKDIR /data

CMD ["/bin/bash"]
