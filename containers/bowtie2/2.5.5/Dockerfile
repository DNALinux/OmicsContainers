FROM continuumio/miniconda3

LABEL    software="bowtie2" \
    maintainer="Sebastian Bassi <sebastian@toyoko.io>"

ARG software_version=2.5.5

RUN conda config --add channels conda-forge && \
    conda config --add channels bioconda && \
    conda install -y conda-forge::libgcc-ng ncurses bowtie2=${software_version} && \
    conda clean --all --yes

CMD ["/bin/sh"]
