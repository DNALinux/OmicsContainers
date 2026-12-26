################## BASE IMAGE ######################
FROM ubuntu:latest

################## METADATA ######################
LABEL base_image="ubuntu:latest"
LABEL version="1"
LABEL software="diann"
LABEL software.version="2.0"
LABEL maintainer="Yasset Perez-Riverol <ypriverol@gmail.com>"
LABEL about.summary="DIA-NN - a universal software for data-independent acquisition (DIA) proteomics data processing."
LABEL about.home="https://github.com/vdemichev/DiaNN"
LABEL about.documentation="https://github.com/vdemichev/DiaNN"
LABEL about.license_file="https://github.com/vdemichev/DiaNN/LICENSE.txt"
LABEL about.license="SPDX:CC-BY-NC-4.0"
LABEL about.tags="Proteomics"

################## INSTALLATION ######################

ENV DEBIAN_FRONTEND noninteractive

## Update and install packages
RUN apt-get update -y && apt-get install -y \
    build-essential \
    libgomp1 \
    ca-certificates \
    wget \
    unzip \
    locales

RUN sed -i '/en_US.UTF-8/s/^# //g' /etc/locale.gen && \
    locale-gen

## Temp directory
RUN mkdir -p /opt/software

## Download and install DIA-NN 2.0
RUN cd /opt/software && \
    wget https://github.com/vdemichev/DiaNN/releases/download/2.0/DIA-NN-2.0-Academia-Linux.zip && \
    unzip -q DIA-NN-2.0-Academia-Linux.zip && \
    mkdir -p /usr/diann/2.0 && \
    cp -a diann-2.0/. /usr/diann/2.0/ && \
    mv /usr/diann/2.0/diann-linux /usr/diann/2.0/diann && \
    chmod 755 /usr/diann/2.0/diann && \
    rm -rf /opt/software

ENV PATH="$PATH:/usr/diann/2.0"

WORKDIR /data/
