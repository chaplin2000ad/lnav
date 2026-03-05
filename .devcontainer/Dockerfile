FROM mcr.microsoft.com/devcontainers/cpp:1-debian-12

# Install lnav build dependencies
RUN apt-get update && export DEBIAN_FRONTEND=noninteractive \
    && apt-get -y install --no-install-recommends \
        build-essential \
        cmake \
        ninja-build \
        libncursesw5-dev \
        libpcre2-dev \
        libsqlite3-dev \
        libreadline-dev \
        zlib1g-dev \
        libbz2-dev \
        libcurl4-openssl-dev \
        libarchive-dev \
        autoconf \
        automake \
        libtool \
        pkg-config