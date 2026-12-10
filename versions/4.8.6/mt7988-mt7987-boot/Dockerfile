FROM ubuntu:22.04

ARG DEBIAN_FRONTEND=noninteractive

ENV LANG=C.UTF-8 \
    LC_ALL=C.UTF-8 \
    CROSS_COMPILE=aarch64-linux-gnu-

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        bc \
        bison \
        build-essential \
        ca-certificates \
        device-tree-compiler \
        flex \
        gcc-aarch64-linux-gnu \
        libssl-dev \
        python3 \
        python3-pyelftools \
        python-is-python3 \
        swig \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /work

CMD ["bash"]
