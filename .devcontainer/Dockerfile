FROM debian:trixie-slim

# Install system dependencies
RUN apt-get update && export DEBIAN_FRONTEND=noninteractive \
    && apt-get install -y \
    curl git vim ca-certificates python3-minimal \
    texlive texlive-latex-extra texlive-latex-recommended pdf2svg \
    && rm -rf /var/lib/apt/lists/* \
    && update-ca-certificates
