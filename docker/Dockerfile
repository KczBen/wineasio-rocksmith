FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN dpkg --add-architecture i386 && \
    apt-get update && apt-get install -y \
    # Build tools
    build-essential \
    gcc-multilib \
    g++-multilib \
    make \
    cmake \
    ninja-build \
    pkg-config \
    # Clang + clangd
    clang \
    clang-tools \
    clangd \
    libc6-dev-i386 \
    # Wine
    libwine-dev \
    libwine-dev:i386 \
    wine32 \
    wine64 \
    winbind \
    # Audio
    libjack-jackd2-dev \
    libjack-jackd2-dev:i386 \
    libasound2-dev \
    libasound2-dev:i386 \
    # Useful extras
    gdb \
    git \
    curl \
    && rm -rf /var/lib/apt/lists/*