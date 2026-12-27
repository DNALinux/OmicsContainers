FROM condaforge/miniforge3:latest

LABEL    software="PEAR" \
    base_image="condaforge/miniforge3:latest" \
    about.summary="PEAR is an ultrafast, memory-efficient and highly accurate pair-end read merger. It is fully parallelized and can run with as low as just a few kilobytes of memory." \
    about.home="https://www.h-its.org/software/pear-paired-end-read-merger/" \
    software.version="0.9.11-conda" \
    upstream.version="0.9.11" \
    version="1" \
    about.copyright="Exelixis Lab" \
    about.license="CC-BY-NC-SA-3.0" \
    maintainer="Sebastian Bassi <sebastian@toyoko.io>" \
    about.tags=""

USER root
ENV DEBIAN_FRONTEND=noninteractive

RUN conda install -y -n base -c conda-forge -c bioconda pear=0.9.11 && \
    conda clean --all --yes

ENV PATH="/opt/conda/bin:${PATH}"

CMD ["/bin/bash"]
