# syntax=docker/dockerfile:1
#
# Runtime for the Google DeepMind "science-skills" collection, limited to the
# skills that are pure HTTP clients. Those 32 skills have no native binaries and
# no per-skill dependencies beyond polite-http (plus python-dotenv for the eight
# scripts that read a .env file), so they share one image instead of 32.
#
# The upstream scripts are vendored as science-skills-1.4.0.tar.gz in this
# directory rather than downloaded at build time. The tarball is the one
# published for the upstream v1.4.0 tag, and its SHA256 is verified on every
# build, so a given image version is reproducible without depending on GitHub
# or on the upstream repository still being reachable. The image version tracks
# the upstream version it carries.
#
#   docker run --rm -v $(pwd):/ftmp -w /ftmp dnalinux/science-api:1.4.0 \
#       python /skills/uniprot_database/scripts/uniprot_tools.py --help
#
# Credentials are read from the environment, so pass them with --env-file or -e:
#
#   docker run --rm --env-file "$HOME/.env" -v $(pwd):/ftmp -w /ftmp \
#       dnalinux/science-api:1.4.0 python /skills/pubmed_database/scripts/pubmed_api.py ...

FROM debian:trixie-slim

ARG SCIENCE_SKILLS_VERSION=1.4.0
ARG SCIENCE_SKILLS_SHA256=c9e183abe9f1b28700ebe6a1c9e031f87ca5ca4df62ffc8167116ed31e1c3bef

LABEL software="science-api" \
    base_image="debian:trixie-slim" \
    container="science-api" \
    about.summary="HTTP API clients from the Google DeepMind science-skills collection, for 32 bioinformatics databases and services" \
    about.home="https://github.com/google-deepmind/science-skills" \
    software.version="1.4.0" \
    upstream.version="1.4.0" \
    version="1" \
    about.copyright="Google LLC (science-skills scripts, Apache-2.0)" \
    about.license="Apache-2.0" \
    about.license_file="/opt/science-skills/LICENSE" \
    maintainer="Sebastian Bassi <sebastian@toyoko.io>" \
    about.tags="rest-api,databases,annotation,literature,proteomics,genomics"

ENV DEBIAN_FRONTEND=noninteractive

# python3 on trixie is 3.13, above the requires-python >=3.10 declared by every
# upstream script. ca-certificates is needed for the HTTPS calls the scripts make.
RUN apt-get update && apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        jq \
        python3 \
        python3-venv \
    && rm -rf /var/lib/apt/lists/*

# The three dependencies of the whole image. Pre-installing them into a venv
# means no PyPI round trip at run time; the scripts would otherwise resolve
# their PEP 723 inline dependencies on every invocation.
#
# jmespath provides the "jp" JSON filter, which replaces the
# "uvx --from jmespath jp" pattern used by the upstream docs. The wheel installs
# the script as jp.py, so it is exposed under its documented name here.
RUN python3 -m venv /opt/science/venv && \
    /opt/science/venv/bin/pip install --no-cache-dir --upgrade pip && \
    /opt/science/venv/bin/pip install --no-cache-dir \
        "polite-http==0.1.5" \
        "python-dotenv==1.2.4" \
        "jmespath==1.1.0" && \
    ln -s /opt/science/venv/bin/jp.py /opt/science/venv/bin/jp

# Unpack the vendored upstream release. The checksum is verified on every build,
# so a corrupted or substituted tarball fails the build.
COPY science-skills-1.4.0.tar.gz /tmp/science-skills.tar.gz
RUN echo "${SCIENCE_SKILLS_SHA256}  /tmp/science-skills.tar.gz" | sha256sum -c - && \
    mkdir -p /opt/science-skills && \
    tar -xzf /tmp/science-skills.tar.gz -C /opt/science-skills --strip-components=1 && \
    rm -f /tmp/science-skills.tar.gz

# Keep only the skills this image can actually run. The other eight upstream
# skills need a different runtime: alphagenome_* and predictingthepast need
# jax/alphagenome, pymol needs PyMOL, and credentials, uv and
# workflow_skill_creator are prose or plain shell with no image of their own.
#
# The upstream SKILL.md files are dropped as well: they carry the upstream
# frontmatter format, and the agent-facing documentation belongs to Tonina,
# which consumes this image. The references/ directories stay, because they hold
# the API details and citation metadata the skills need at run time.
RUN set -eux; \
    cd /opt/science-skills/skills; \
    mkdir -p /skills; \
    for s in \
        alphafold_database_fetch_and_analyze \
        chembl_database \
        clinical_trials_database \
        clinvar_database \
        dbsnp_database \
        embl_ebi_ols \
        encode_ccres_database \
        ensembl_database \
        foldseek_structural_search \
        gnomad_database \
        gtex_database \
        human_protein_atlas_database \
        interpro_database \
        jaspar_database \
        literature_search_arxiv \
        literature_search_biorxiv \
        literature_search_europepmc \
        literature_search_openalex \
        ncbi_sequence_fetch \
        openfda_database \
        opentargets_database \
        pdb_database \
        protein_sequence_msa \
        protein_sequence_similarity_search \
        pubchem_database \
        pubmed_database \
        quickgo_database \
        reactome_database \
        string_database \
        ucsc_conservation_and_tfbs \
        unibind_database \
        uniprot_database \
    ; do \
        test -d "$s" || { echo "missing skill: $s" >&2; exit 1; }; \
        mkdir -p "/skills/$s"; \
        cp -r "$s/scripts" "/skills/$s/"; \
        if [ -d "$s/references" ]; then cp -r "$s/references" "/skills/$s/"; fi; \
    done; \
    rm -rf /opt/science-skills/skills \
           /opt/science-skills/plugin.json \
           /opt/science-skills/CONTRIBUTING.md \
           /opt/science-skills/README.md

# A small helper so the image is self-describing when run with no arguments.
COPY science-api /usr/local/bin/science-api
RUN chmod +x /usr/local/bin/science-api

ENV PATH="/opt/science/venv/bin:${PATH}"

# Eight of the upstream scripts load credentials with
# dotenv.load_dotenv(os.path.expanduser("~/.env")). Pointing HOME at the mount
# point makes that resolve to the .env file in the mounted working directory,
# which is where Tonina skills keep it. A missing .env is not an error:
# python-dotenv silently does nothing, and --env-file or -e work as usual.
ENV HOME=/ftmp

WORKDIR /ftmp

CMD ["science-api", "list"]
