FROM debian:12-slim AS fetcher

ARG TARGETARCH
ARG KMC_VERSION=3.2.4
ARG KMC_SHA256_AMD64=158f2084f8d928b3f33b8aaf7d1220fee4183bf46837787e5e6b16bbdf54d31d
ARG KMC_SHA256_ARM64=3049745a71c4219fb05cf003a53b03a9f434e8afacb79c710488f1aefae0a9c8

RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
      ca-certificates \
      curl; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /opt/kmc

RUN set -eux; \
    arch="${TARGETARCH:-$(dpkg --print-architecture)}"; \
    case "${arch}" in \
      amd64) asset_arch="x64"; sha256="${KMC_SHA256_AMD64}" ;; \
      arm64) asset_arch="arm64"; sha256="${KMC_SHA256_ARM64}" ;; \
      *) echo "Unsupported TARGETARCH: ${arch}" >&2; exit 1 ;; \
    esac; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fL \
      "https://github.com/refresh-bio/KMC/releases/download/v${KMC_VERSION}/KMC${KMC_VERSION}.linux.${asset_arch}.tar.gz" \
      -o /tmp/kmc.tar.gz; \
    echo "${sha256}  /tmp/kmc.tar.gz" | sha256sum -c -; \
    tar -xzf /tmp/kmc.tar.gz -C /opt/kmc; \
    chmod 0755 /opt/kmc/bin/kmc /opt/kmc/bin/kmc_tools /opt/kmc/bin/kmc_dump; \
    rm -f /tmp/kmc.tar.gz

FROM debian:12-slim

LABEL maintainer="taffish@163.com"

COPY --from=fetcher /opt/kmc /opt/kmc

ENV PATH=/opt/kmc/bin:${PATH}

RUN set -eux; \
    command -v kmc >/dev/null; \
    command -v kmc_tools >/dev/null; \
    command -v kmc_dump >/dev/null; \
    test -f /opt/kmc/bin/libkmc_core.a; \
    test -f /opt/kmc/include/kmc_runner.h; \
    kmc 2>&1 | grep -F "K-Mer Counter (KMC) ver. 3.2.4" >/dev/null; \
    kmc_tools 2>&1 | grep -F "kmc_tools ver. 3.2.4" >/dev/null; \
    kmc_dump 2>&1 | grep -F "KMC dump ver. 3.2.4" >/dev/null; \
    mkdir -p /tmp/kmc-check/tmp; \
    cd /tmp/kmc-check; \
    printf '@r1\nACGTACGT\n+\nFFFFFFFF\n@r2\nACGTTCGT\n+\nFFFFFFFF\n' > reads.fq; \
    kmc -k3 -m2 -ci1 -t1 reads.fq reads_k3 tmp >/tmp/kmc-check.log 2>&1; \
    test -s reads_k3.kmc_pre; \
    test -s reads_k3.kmc_suf; \
    kmc_tools transform reads_k3 dump dump.txt >/tmp/kmc-tools-check.log 2>&1; \
    grep -E '^ACG[[:space:]]+7$' dump.txt >/dev/null; \
    kmc_dump reads_k3 dump2.txt >/tmp/kmc-dump-check.log 2>&1; \
    grep -E '^ACG[[:space:]]+7$' dump2.txt >/dev/null; \
    gzip -c reads.fq > reads.fq.gz; \
    kmc -k3 -m2 -ci1 -t1 reads.fq.gz reads_gz tmp >/tmp/kmc-gzip-check.log 2>&1; \
    test -s reads_gz.kmc_pre; \
    test -s reads_gz.kmc_suf; \
    rm -rf /tmp/kmc-check /tmp/kmc-check.log /tmp/kmc-tools-check.log /tmp/kmc-dump-check.log /tmp/kmc-gzip-check.log

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=kmc
