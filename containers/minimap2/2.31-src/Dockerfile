# Stage 1: Build environment
FROM debian:trixie-slim AS builder

RUN apt-get update && apt-get install -y \
    wget \
    ca-certificates \
    build-essential \
    zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /tmp

# Download version 2.31
RUN wget https://github.com/lh3/minimap2/archive/refs/tags/v2.31.tar.gz \
    && tar -xzf v2.31.tar.gz

WORKDIR /tmp/minimap2-2.31

# Conditional compilation based on the target architecture
RUN if [ "$(uname -m)" = "x86_64" ]; then \
        echo "Building for x86_64..." && \
        make; \
    elif [ "$(uname -m)" = "aarch64" ]; then \
        echo "Building for ARMv8 (64-bit)..." && \
        make arm_neon=1 aarch64=1; \
    else \
        echo "Platform $(uname -m) not explicitly handled, attempting default make..." && \
        make; \
    fi

# Stage 2: Final runtime image
FROM debian:trixie-slim

LABEL software="minimap2" \
      maintainer="Sebastian Bassi <sebastian@toyoko.io>" \
      base_image="debian:trixie-slim" \
      container="minimap2" \
      about.summary="Versatile pairwise aligner for genomic and spliced nucleotide sequences" \
      about.home="https://github.com/lh3/minimap2" \
      software.version="2.31-src" \
      upstream.version="2.31" \
      version="1" \
      extra.identifiers.biotools="minimap2" \
      about.license="MIT" \
      extra.binaries="/usr/local/bin/minimap2"

# Install runtime dependency
RUN apt-get update && apt-get install -y \
    zlib1g \
    && rm -rf /var/lib/apt/lists/*

# Copy binary from builder
COPY --from=builder /tmp/minimap2-2.31/minimap2 /usr/local/bin/minimap2

WORKDIR /data

ENTRYPOINT ["minimap2"]
CMD ["--help"]
