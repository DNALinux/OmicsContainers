# EvidentialGene

This directory contains a Dockerfile for **EvidentialGene**, a genome informatics pipeline for evidence-directed gene construction in eukaryotes.

## What is EvidentialGene?

**EvidentialGene** (http://arthropods.eugenes.org/EvidentialGene/evigene/) is a genome informatics project for evidence-directed gene construction for eukaryotes. Version `23jul15` is installed under `/opt/evigene` from the upstream EvidentialGene tarball on top of `biocontainers/biocontainers:v1.2.0_cv2`.

## Available images

Built from the `23jul15` directory. There is no version directory beyond `23jul15`.

## Building the image

```bash
cd 23jul15
docker build -t evidential-gene:23jul15 .
```

## Smoke test

The image sets the EvidentialGene `evigene/scripts` directories on `PATH`:

```bash
docker run -it --rm evidential-gene:23jul15 bash -c 'ls /opt/evigene/scripts | head'
```

## License

EvidentialGene is in the public domain. The Dockerfile records `about.license="Public Domain"`.
