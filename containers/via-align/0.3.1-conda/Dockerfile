FROM debian:trixie-slim

LABEL software="via-align" \
    base_image="debian:trixie-slim" \
    container="via-align" \
    about.summary="Fast search and alignment of protein structures" \
    about.home="https://github.com/anthropics/via-align" \
    software.version="0.3.1" \
    upstream.version="0.3.1" \
    version="1" \
    about.license="Apache-2.0" \
    maintainer="Sebastian Bassi <sebastian@toyoko.io>" \
    about.tags="protein,structure,alignment,structural-biology,bioinformatics"

ARG software_version=0.3.1
ARG vialign_commit=429759f549cd9c59c501ae5212abb82da886b916

ENV PATH="/opt/miniconda3/envs/via-align/bin:/opt/miniconda3/bin:/usr/local/bin:${PATH}"
ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        wget ca-certificates git \
        g++ make zlib1g-dev && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/* /tmp/* && \
    useradd --create-home --shell /bin/bash dnalinux

RUN if [ $(uname -m) = x86_64 ] ; then arch=x86_64; \
    elif [ $(uname -m) = aarch64 ] ; then arch=aarch64; \
    else echo "Architecture $(uname -m) is not supported" >&2; exit 1; \
    fi && wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-${arch}.sh \
    && bash Miniconda3-latest-Linux-${arch}.sh -b -p /opt/miniconda3 \
    && rm -f Miniconda3-latest-Linux-${arch}.sh

RUN conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main && \
    conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r && \
    conda config --remove channels defaults || true && \
    conda config --add channels bioconda && \
    conda config --add channels conda-forge && \
    conda install --yes mamba && \
    mamba create --yes -n via-align dssp && \
    conda clean --all --yes && \
    mamba clean --all --yes && \
    chmod -R a+rX /opt/miniconda3

RUN mkdir /tmp/via-align && cd /tmp/via-align && \
    git init --initial-branch=main && \
    git config advice.detachedHead false && \
    git remote add origin https://github.com/anthropics/via-align.git && \
    git fetch --depth 1 origin ${vialign_commit} && \
    git checkout FETCH_HEAD && \
    make -j$(nproc) FORMS=all install PREFIX=/usr/local && \
    via-align version && \
    via-align /usr/local/share/via-align/example/1mbo.cif /usr/local/share/via-align/example/1ash.cif | grep -w 17.45 && \
    cd / && rm -rf /tmp/via-align /root/.cache

USER dnalinux
WORKDIR /home/dnalinux

CMD ["/bin/bash"]

# Usage examples:
# docker run -it --rm dnalinux/via-align:0.3.1-conda via-align version
# docker run -it --rm -v $(pwd):/home/dnalinux dnalinux/via-align:0.3.1-conda \
#     via-align query.pdb target_folder/
