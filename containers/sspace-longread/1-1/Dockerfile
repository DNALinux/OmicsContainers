FROM debian:sid

LABEL software="SSPACE-LongRead" \
    software.version="1-1" \
    about.license="Free for academic use only"

RUN apt-get -y -m update && apt-get install -y libperl4-corelibs-perl

COPY SSPACE-LongRead.pl .


