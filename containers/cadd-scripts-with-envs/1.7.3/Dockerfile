FROM condaforge/miniforge3:latest

ARG CADD_VERSION=1.7.3
ARG CADD_CONFIG_VERSION=1.7

LABEL software="cadd-scripts-with-envs" \
    software.version="$CADD_VERSION" \
    maintainer="Marius Bjoernstad <pmb@fa2k.net>" \
    version="1" \
    about.summary="CADD is a tool for scoring the deleteriousness of single nucleotide variants as well as insertion/deletions variants in the human genome" \
    about.home="https://cadd.gs.washington.edu/" \
    about.documentation="https://github.com/BioContainers/containers/blob/master/cadd-scripts-with-envs/$CADD_VERSION/README.md" \
    about.license="Custom License" \
    about.license_file="https://github.com/kircherlab/CADD-scripts/blob/v$CADD_VERSION/LICENSE" \
    extra.binaries="/opt/conda/bin/cadd.sh" \
    about.tags="Genomics, Human geneitcs" \
    base_image="condaforge/miniforge3:latest"

# Need to be root to install apt packages
USER root

# Install ps command required by some tools
RUN apt-get update && \
        apt-get install -y procps curl && \
        apt-get clean && \
        apt-get purge && \
        rm -rf /var/lib/apt/lists/* /tmp/*

# Install snakemake and tabix. bgzip (tabix package) is required by the pipeline.
# CADD-scripts 1.7 requires snakemake >= 8.25.2 and conda > 24.7.1.
RUN conda install -y -n base -c conda-forge -c bioconda python=3.12 "conda=25.11.1" "snakemake=8.25.2" tabix && \
        conda clean --all --yes

# Download and untar CADD from github. Create a symlink with lowercase cadd.sh for
# compatibility with conda package.
RUN cd /opt && \
    curl -L https://github.com/kircherlab/CADD-scripts/archive/refs/tags/v${CADD_VERSION}.tar.gz | tar xz && \
    cd CADD-scripts-${CADD_VERSION} && \
    ln -s CADD.sh cadd.sh

# Add CADD.sh and conda to the path
ENV CADD=/opt/CADD-scripts-${CADD_VERSION} \
    PATH=/opt/CADD-scripts-${CADD_VERSION}:/opt/conda/bin:/opt/conda/condabin:$PATH

# Create all conda environments inside the image. In 1.7 the Snakemake DAG only
# reaches the annotation environments through a checkpoint, so
# --conda-create-envs-only alone would only create environment_minimal.yml.
# Use the same env directory names Snakemake computes under --conda-prefix.
RUN set -e; cd /opt/CADD-scripts-${CADD_VERSION} && \
    mkdir -p envs/conda && \
    for envfile in environment_minimal.yml vep.yml esm.yml regulatorySequence.yml mmsplice.yml; do \
        hash=$( (printf '%s' "/opt/CADD-scripts-${CADD_VERSION}/envs/conda"; cat "envs/${envfile}") | md5sum | cut -d' ' -f1 ); \
        cp "envs/${envfile}" "envs/conda/${hash}_.yaml" && \
        conda env create --no-default-packages --prefix "envs/conda/${hash}_" --file "envs/${envfile}" && \
        touch "envs/conda/${hash}_.env_setup_done"; \
    done && \
    conda clean --all --yes
