FROM debian:trixie-slim

LABEL software="pyDOCK" \
    base_image="debian:trixie-slim" \
    container="pyDOCK" \
    about.summary="All-in-one UCSF DOCK 3.8 in Python for receptor preparation, ligand building and molecular docking" \
    about.home="https://github.com/docking-org/pyDOCK" \
    software.version="0.9.0-pip" \
    upstream.version="0.9.0" \
    version="1" \
    about.copyright="Shoichet Lab, UCSF" \
    about.license="BSD-3-Clause" \
    about.license_file="https://github.com/docking-org/pyDOCK/blob/v0.9.0/LICENSE" \
    maintainer="Sebastian Bassi <sebastian@toyoko.io>" \
    about.tags="docking,molecular-docking,structural-biology,protein-ligand,bioinformatics"

ARG software_version=0.9.0

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        python3 \
        python3-pip \
        python3-venv \
    && apt-get clean && \
    rm -rf /var/lib/apt/lists/* /tmp/* && \
    useradd --create-home --shell /bin/bash dnalinux

RUN python3 -m venv /pyDOCK && \
    /pyDOCK/bin/pip install --no-cache-dir --upgrade pip && \
    /pyDOCK/bin/pip install --no-cache-dir "ucsf-dock==${software_version}" && \
    /pyDOCK/bin/pydock --help > /dev/null && \
    chmod -R a+rX /pyDOCK

# Example receptor/ligand pair from the upstream pyDOCK test suite (v0.9.0).
COPY testdata /usr/local/share/pyDOCK/testdata
RUN chmod -R a+rX /usr/local/share/pyDOCK

ENV PATH="/pyDOCK/bin:${PATH}"

USER dnalinux
WORKDIR /home/dnalinux

CMD ["/bin/bash"]

# Usage examples:
# docker run -it --rm dnalinux/pydock:0.9.0-pip pydock --help
# docker run -it --rm -v $(pwd):/home/dnalinux dnalinux/pydock:0.9.0-pip \
#     pydock blastermaster run setup --rec rec.pdb --lig xtal-lig.pdb
