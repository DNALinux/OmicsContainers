FROM condaforge/miniforge3:latest

LABEL base_image="condaforge/miniforge3:latest" \
    container="redundans" \
    version="1" \
    software="Redundans" \
    software.version="2.01" \
    upstream.version="2.01" \
    about.summary="Redundans pipeline assists an assembly of heterozygous genomes" \
    about.home="https://github.com/Gabaldonlab/redundans" \
    about.license="GPL-3.0-or-later" \
    about.tags="genomics,assembly,scaffolding" \
    maintainer="Sebastian Bassi <sebastian@toyoko.io>"

USER root
ENV DEBIAN_FRONTEND=noninteractive

RUN conda create -y -n redundans -c conda-forge -c bioconda python=3.10 redundans=2.01 && \
    conda clean --all --yes

ENV PATH="/opt/conda/envs/redundans/bin:/opt/conda/bin:${PATH}"

WORKDIR /data

CMD ["/bin/bash"]
