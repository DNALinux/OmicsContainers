[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25403044.svg)](https://doi.org/10.5281/zenodo.25403044)
[![License](https://img.shields.io/badge/License-Apache%202.0-orange.svg)](LICENSE.md)
[![Release v1.1.1](https://img.shields.io/badge/release-v1.0.0-2563eb.svg)](https://github.com/DNALinux/OmicsContainers/releases/tag/v1.1.1)


![An old rock in the desert](/imgs/omics.png) 

# Omics Containers

This is a curated collection of containers for bioinformatics, developed as part of the [DNALinux](https://dnalinux.com/) project. It is based on the [BioContainers project](https://github.com/BioContainers/containers). All containers are hosted at [Docker Hub](https://hub.docker.com/u/dnalinux).

## Available containers

Containers are grouped by category. Each name links to its directory, which contains the Dockerfile(s), available tags and usage notes.

---

### Index
1. [Data Access & Literature](#1-data-access--literature)
2. [Sequence Processing & Quality Control](#2-sequence-processing--quality-control)
3. [Assembly, Scaffolding & Quality](#3-assembly-scaffolding--quality)
4. [Alignment, Search & Variant Calling](#4-alignment-search--variant-calling)
5. [Annotation & Functional Genomics](#5-annotation--functional-genomics)
6. [Comparative Genomics & Phylogenetics](#6-comparative-genomics--phylogenetics)
7. [Specialized Omics & Imaging](#7-specialized-omics--imaging)
8. [Utilities, Runtimes & AI Tools](#8-utilities-runtimes--ai-tools)

---

### 1. Data Access & Literature
* [NCBI Datasets](/containers/NCBI-Datasets) — Download genome sequences, annotations, and metadata from NCBI.
* [SRA Toolkit](/containers/sra-toolkit) — Download and convert sequencing data from the NCBI Sequence Read Archive.
* [NCBI Tools (legacy)](/containers/ncbi-tools-bin) — Legacy NCBI text-based utilities and libraries.
* [PaperJev](/containers/paperjev) — Retrieve PubMed papers, summarize PDF themes with local LLMs, and filter by relevance.

### 2. Sequence Processing & Quality Control
* [FastQC](/containers/fastqc) — Quality control checks for high-throughput sequencing data.
* [fastp](/containers/fastp) — Ultra-fast FASTQ preprocessor for QC, filtering, and adapter trimming.
* [Trimmomatic](/containers/trimmomatic) — Flexible read trimming for Illumina NGS data.
* [PEAR](/containers/pear) — Memory-efficient paired-end read merger.

### 3. Assembly, Scaffolding & Quality
* **Assemblers:**
  * [SPAdes](/containers/spades) — Genome assembler for isolate and single-cell datasets.
  * [MEGAHIT](/containers/megahit) — Ultra-fast, memory-efficient assembler for metagenomes and single genomes.
  * [Hifiasm](/containers/hifiasm) — Haplotype-resolved *de novo* assembler for PacBio HiFi reads.
  * [MitoHiFi](/containers/mitohifi) — Assemble mitochondrial genomes from PacBio HiFi reads.
* **Scaffolding & Finishing:**
  * [3D-DNA](/containers/3d-dna) — Hi-C-based scaffolding and chromosome-length assembly.
  * [AllHiC](/containers/allhic) — Hi-C scaffolding of contigs.
  * [Redundans](/containers/redundans) — Scaffolding and reduction of heterozygous assemblies.
  * [SSPACE-LongRead](/containers/sspace-longread) — Long-read scaffolder for pre-assembled contigs.
  * [LR_Gapcloser](/containers/lr_gapcloser) — Close gaps in assemblies using long reads.
  * [gfatools](/containers/gfatools) — Manipulate GFA/rGFA assembly and pangenome graphs.
* **Evaluation & Polishing:**
  * [QUAST](/containers/quast) — Evaluate genome assemblies by computing quality metrics.
  * [Pilon](/containers/pilon) — Automated assembly improvement and variant detection.

### 4. Alignment, Search & Variant Calling
* **Aligners:**
  * [BWA](/containers/bwa) / [BWA-MEM2](/containers/bwa-mem2) — Burrows-Wheeler Aligner for short reads (standard & high-speed).
  * [Bowtie 2](/containers/bowtie2) — Ultrafast read aligner for short reads.
  * [Minimap2](/containers/minimap2) — Versatile aligner for genomic and spliced nucleotide sequences.
* **Alignment Filtering:**
  * [samclip](/containers/samclip) — Filter SAM alignments for soft and hard clipped ends.
* **Sequence Search:**
  * [BLAST+](/containers/blast2) — NCBI tool for searching nucleotide and protein databases.
  * [LOSAT](/containers/LOSAT) — Fast Rust reimplementation of NCBI BLAST+ local search and database tools.
  * [DIAMOND](/containers/diamond-aligner) — Accelerated BLAST-compatible sequence aligner.
  * [HMMER](/containers/hmmer) — Profile hidden Markov models for protein analysis.
* **Variant Analysis:**
  * [GATK](/containers/gatk) — Variant discovery and genotyping framework.
  * [bcftools](/containers/bcftools) — Variant calling and VCF/BCF file manipulation.
  * [NanoCaller](/containers/nanocaller) — Call SNPs and indels from long-read data.
  * [CADD](/containers/cadd-scripts-with-envs) — Score deleteriousness of human SNVs and indels.
  * [METAL](/containers/metal) — Meta-analysis of large-scale GWAS studies.

### 5. Annotation & Functional Genomics
* **Prokaryotic & Eukaryotic Annotation:**
  * [Bakta](/containers/bakta) — Rapid, standardized annotation of bacterial genomes, MAGs, and plasmids.
  * [DeepGeneFinder](/containers/deepgenefinder) — Deep-learning gene prediction for prokaryotic genomes and metagenomes (GPU).
  * [Prokka](/containers/prokka) — Rapid prokaryotic genome annotation.
  * [funannotate](/containers/funannotate) — Eukaryotic genome prediction, annotation, and comparison pipeline.
  * [EvidentialGene](/containers/evidential-gene) — Evidence-directed gene construction pipeline.
* **Functional & Specialized Annotation:**
  * [antiSMASH](/containers/antismash) — Detection and analysis of secondary metabolite gene clusters.
  * [InterProScan](/containers/interpro) — Scan protein sequences against InterPro databases.
  * [KofamScan](/containers/kofamscan) — KEGG Orthology-based gene function annotation via HMMs.
  * [eggNOG-mapper](/containers/eggnog-mapper) — Functional annotation of sequences using eggNOG orthology assignments.
  * [RepeatMasker](/containers/repeatmasker) — Screen DNA sequences for repeats and low-complexity regions.

### 6. Comparative Genomics & Phylogenetics
* [OrthoFinder](/containers/orthofinder) — Infer orthogroups, gene trees, and rooted species trees.
* [Clustal Omega](/containers/clustalo) — Accurate multiple sequence alignment of protein sequences.
* [MUSCLE](/containers/muscle) — High-throughput multiple sequence aligner.
* [PHYLIP](/containers/phylip) — Package of programs for inferring phylogenies.
* [CVTree](/containers/cvtree) — Composition-vector-based phylogenetic tree construction.
* [RSAT](/containers/rsat) — Regulatory sequence analysis tools (motif discovery, TF binding).

### 7. Specialized Omics & Imaging
* **Metagenomics:**
  * [anvi'o](/containers/anvio) — Analysis and visualization platform for metagenomics and pangenomics.
  * [CheckM2](/containers/checkm2) — Assessment of genome bin quality using machine learning.
* **Transcriptomics & Single-Cell:**
  * [scRNA-seq R workflow](/containers/scrnaseq_r_workflow) — R environment for single-cell RNA-seq integration and clustering.
  * [single-cell-rna-qc](/containers/single-cell-rna-qc) — Python QC pipeline for single-cell RNA-seq data using scanpy/scverse best practices.
  * [BLAZE](/containers/blaze) — Barcode identification from long reads for single-cell gene expression.
* **DNA Methylation & Modified Bases:**
  * [DNMTools](/containers/DNMTools) — Analyze DNA methylation from WGBS, RRBS and Nanopore sequencing data.
  * [modkit](/containers/modkit) — Summarize and analyze modified bases in Oxford Nanopore BAM files.
* **Proteomics & Mass Spectrometry:**
  * [OpenMS](/containers/openms) — Tools and C++ libraries for MS/MS data analysis.
  * [DIA-NN](/containers/diann) — Processing data-independent acquisition (DIA) proteomics data.
* **Structural Biology:**
  * [pyDOCK](/containers/pyDOCK) — Molecular docking and virtual screening with UCSF DOCK 3.8 in Python.
  * [via-align](/containers/via-align) — Fast search and alignment of protein structures.
* **Imaging & Browsers:**
  * [Cellpose](/containers/cellpose) — Generalist algorithm for cell and nucleus segmentation.
  * [DIPY](/containers/dipy) — Computational anatomy and diffusion MRI analysis.
  * [JBrowse 2](/containers/jbrowse2) — Next-generation genome browser CLI.
  * [Spindle](/containers/spindle) — Rust and WebAssembly genome browser, served as a local web application.

### 8. Utilities, Runtimes & AI Tools
* **Genomic Utilities:**
  * [samtools](/containers/samtools) — Process SAM, BAM, and CRAM alignment files.
  * [bedtools](/containers/bedtools) — Suite of utilities for feature manipulation and overlap analysis.
  * [bedGraphToBigWig](/containers/bedGraphToBigWig) — Convert bedGraph tracks to bigWig format.
  * [tabix](/containers/tabix) — Generic indexer for TAB-delimited genomic position files.
  * [Jellyfish](/containers/jellyfish) — Fast, memory-efficient k-mer counting.
  * [Primer3](/containers/primer3) — Design PCR primers and flanking oligonucleotides.
* **Base Images & Libraries:**
  * [biocontainers](/containers/biocontainers) — Base image for BioDocker/BioContainers distributions.
  * [Python](/containers/Python) — Free-threaded Python builds (GIL-disabled).
  * [Biopython](/containers/biopython) — Python library for computational biology.
  * [pyBigWig](/containers/pyBigWig) — Python library for reading and writing bigWig files.
  * [Dask](/containers/dask) — Library for parallel computing in Python.
* **AI Applications:**
  * [takollama](/containers/takollama) — Local LLM integration and agentic AI application for biology (packaged with `uv`).
* **Agent Skills:**
  * [science-api](/containers/science-api) — HTTP API clients for 32 bioinformatics databases and services, from the Google DeepMind science-skills collection.
  * [protein-figure-skill](/containers/protein-figure-skill) — Publication-ready 3D protein structure figures with PyMOL-PUB and PyMOL 2.5.0.
  * [biofigure](/containers/biofigure) — Scientific figure design skill for coding assistants, with editable R/Python code for biological and multi-omics data.
  * [biosamples](/containers/biosamples) — Reference corpus, format detector/validator, MCP server, web app and Claude skill for 106 bioinformatics file formats.
## FAQ

#### Why another biocontainer project?

The original BioContainers project contains many containers that are over five years old, with outdated bioinformatics software and based on older Linux versions. The goal of Omics Containers is to provide up-to-date software whenever possible, both at the operating system level and for bioinformatics tools. Additionally, it aims to make the containers compatible with multiple architectures when available.

#### How do I use a container? 

You can use it from source and build a docker image. If you don't want to build the image yourself, you can pull it from [Docker Hub](https://hub.docker.com/u/dnalinux).
Once you have the image, you can run it to instanciate a container.

#### How do I build a docker image?

Go to the relevant container directory under `containers/`, and run:

```
docker build -t name .
```

#### How do I pull a docker image?

Search for the docker image you want in [Docker Hub](https://hub.docker.com/u/dnalinux), select the version and run:

```
docker pull dnalinux/bwa
```

#### How do I run a docker image?

Each docker image has its own way to run it, see the **overview** section in DockerHub or the Dockerfile.

#### How do I request a new container?

Open an issue in this repo telling which program you need.

#### Who is behind Omics Containers?

Omics Containers is supported by [DNALinux](https://dnalinux.com/), [Toyoko Bio](https://www.toyoko.io/), and a dedicated bioinformatics community.

#### Is it free?

Yes, every file in this repository is un the [Apache 2.0](http://www.apache.org/licenses/LICENSE-2.0) license, unless noted (some files comes with their own license). If you run these container in a cloud provider, they may charge you for the computer time needed to run the containers. 

## Related Resources

- **Tonina** — https://github.com/DNALinux/tonina
- **DNALinux Docker Hub** — https://hub.docker.com/u/dnalinux
- **DNALinux** — https://dnalinux.com/
- **Toyoko Bio** — https://toyoko.io/
- **BioContainers** — https://github.com/BioContainers/containers

## Authors

- [Sebastian Bassi](https://www.github.com/sbassi)
- [Virginia Gonazalez](https://www.github.com/virmax)
- [Gretta Yagudayev](https://www.github.com/gyagu98)
- Tristan Yang
- [Diya Sandeep Nair](https://github.com/diyanair30)
- [Facundo Mercado](https://www.github.com/Facundo1224)

## How to Cite

If you use OmicsContainers in your research, please cite:

> Bassi, S., González, V., Rozenberg, G. Y., Nair, D. S., Yang, T., & Mercado, F. (2026). OmicsContainers [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25403044

## License

[Apache 2.0](http://www.apache.org/licenses/LICENSE-2.0)

## Feedback

If you have any feedback, please reach out to us at dnalinux@toyoko.io
