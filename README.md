# KMC

KMC counts k-mers in FASTA, FASTQ or BAM files and stores the counts in KMC or KFF databases.

KMC is developed by the [KMC project](https://github.com/refresh-bio/KMC). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `kmc` · `3.2.4-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/kmc/3.2.4-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/kmc) and [GHCR](https://github.com/taffish/kmc/pkgs/container/kmc).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**KMC 3.2.4** includes three programs. Put the selected name after the TAFFISH launcher.

- `kmc` counts k-mers and writes KMC databases.
- `kmc_tools` compares and transforms databases, generates histograms and exports counts.
- `kmc_dump` is the deprecated export command. For new exports, use the `dump` operation of `kmc_tools transform`.

The experimental Python interface is outside this package.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install kmc 3.2.4-r1
```

## Quick Start

Use FASTQ reads in `reads.fq`, reserve the `sample_k27` prefix and create `kmc_tmp/` with enough writable scratch space.

```sh
taf-kmc-v3.2.4-r1 kmc -k27 -m24 -t8 -ci2 reads.fq sample_k27 kmc_tmp
```

Check that both database files, `sample_k27.kmc_pre` and `sample_k27.kmc_suf`, are present.

## Usage

Show TAFFISH app help:

```sh
taf-kmc --help
```

Show the TAFFISH package version:

```sh
taf-kmc --version
```

Show upstream KMC help and version text:

```sh
taf-kmc kmc
taf-kmc -- --help
```

Count 27-mers from a FASTQ file:

```sh
mkdir -p kmc_tmp
taf-kmc kmc -k27 -m24 -t8 -ci2 reads.fq sample_k27 kmc_tmp
```

The output database is split into two files:

```text
sample_k27.kmc_pre
sample_k27.kmc_suf
```

KMC creates many temporary files, so use a writable temporary directory with
enough space. The temporary directory argument is required by upstream KMC.

Count gzipped FASTQ or FASTA input:

```sh
mkdir -p kmc_tmp
taf-kmc kmc -k31 -m32 -t16 -ci1 reads.fq.gz sample_k31 kmc_tmp
taf-kmc kmc -fa -k31 -m32 -t16 genome.fa genome_k31 kmc_tmp
```

Dump a KMC database to text:

```sh
taf-kmc kmc_tools transform sample_k27 dump sample_k27.txt
taf-kmc kmc_dump sample_k27 sample_k27.legacy.txt
```

`kmc_dump` is still included because upstream ships it, but upstream documents
it as deprecated. Prefer `kmc_tools transform ... dump ...` for new work.

Create a histogram:

```sh
taf-kmc kmc_tools transform sample_k27 histogram sample_k27.hist.txt
```

Run a set operation on two KMC databases:

```sh
taf-kmc kmc_tools simple sample_a sample_b union sample_union
taf-kmc kmc_tools simple sample_a sample_b intersect sample_intersect
```

Filter reads by k-mer content:

```sh
taf-kmc kmc_tools filter sample_k27 reads.fq -ci0.5 filtered.fq
```

Because this is a command-mode TAFFISH tool, the first non-option argument is
the in-container command. For normal usage, naming the upstream executable
explicitly is the clearest form:

```sh
taf-kmc kmc -k27 reads.fq sample_k27 kmc_tmp
taf-kmc kmc_tools transform sample_k27 dump sample_k27.txt
taf-kmc kmc_dump sample_k27 sample_k27.txt
```

The app also accepts the common shorthand when the first argument is a KMC
option, because `kmc` is the default command:

```sh
taf-kmc -k27 reads.fq sample_k27 kmc_tmp
taf-kmc -- -k27 reads.fq sample_k27 kmc_tmp
```

This README lists common usage patterns, not the full upstream manual. The
wrapper calls the upstream binaries directly, so official KMC options are
available as-is, including FASTQ, FASTA, multi-FASTA, BAM, KMC input, gzipped
input, KMC/KFF output, RAM-only mode, JSON execution summaries, histograms,
set operations, database transforms, and read filtering.

### TAFFISH help

```sh
taf-kmc-v3.2.4-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/kmc/3.2.4-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

KMC accepts FASTA, FASTQ, BAM or an existing KMC database. The default database consists of two files with the same prefix, `.kmc_pre` and `.kmc_suf`. KFF is an alternative output format. Temporary files need a separate writable location with enough space.

## Technical Details

Release: [v3.2.4-r1](https://github.com/taffish/kmc/tree/v3.2.4-r1) · [Package manifest](https://github.com/taffish/kmc/blob/5f53e8df41a0e75c0220ef84f58d513d772ba27a/taffish.toml) · Image: `ghcr.io/taffish/kmc:3.2.4-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [KMC](https://github.com/refresh-bio/KMC), the fast
disk-based k-mer counter and KMC database manipulation toolkit.

This repository packages upstream KMC 3.2.4 as a TAFFISH tool app. It installs
the official Linux `v3.2.4` binary release for the target architecture and
exposes the upstream `kmc` executable through the versioned `taf-kmc` command.
The same container also includes `kmc_tools`, `kmc_dump`, `libkmc_core.a`, and
`kmc_runner.h` from the upstream binary package.

</details>

<details>
<summary>Installation notes and alternatives</summary>

Install from the public TAFFISH Hub index:

```sh
taf update
taf install kmc
```

Install the exact release:

```sh
taf install kmc 3.2.4-r1
```

To test a local source checkout instead:

```sh
taf install --from .
```

</details>

<details>
<summary>Package</summary>

```text
name: kmc
command: taf-kmc
version: 3.2.4-r1
kind: tool
image: ghcr.io/taffish/kmc:3.2.4-r1
```

</details>

<details>
<summary>Container</summary>

The container image is built from `docker/Dockerfile`. It starts from
`debian:12-slim`, downloads the official KMC 3.2.4 Linux binary archive for
the target architecture, verifies its SHA256 checksum, and installs the
archive under `/opt/kmc`.

The image includes these user-facing commands:

```text
kmc
kmc_tools
kmc_dump
gzip
sh
```

The upstream binary archive also includes:

```text
/opt/kmc/bin/libkmc_core.a
/opt/kmc/include/kmc_runner.h
```

These files are kept for users who need the C++ KMC API from the same package
environment. The experimental upstream Python wrapper `py_kmc_api` is not
included because the official binary release does not ship a compiled Python
module and upstream describes the Python API as experimental and slower than
the native C++ API.

The image is built and validated for:

```text
linux/amd64
linux/arm64
```

The upstream Linux x64 binaries are statically linked. The upstream Linux
arm64 binaries are glibc-linked and run on Debian 12 with only the standard C
runtime libraries. KMC's gzipped input support is built into the upstream
binary; it does not shell out to `gzip` to read `.gz` FASTQ/FASTA files.

The TAFFISH metadata declares a Docker smoke check:

```text
exist: kmc, kmc_tools, kmc_dump, gzip, sh
test:  KMC reports version 3.2.4
test:  kmc_tools and kmc_dump report version 3.2.4
test:  kmc_tools transform/simple/complex/filter help is available
test:  a tiny FASTQ can be counted and dumped with kmc_tools and kmc_dump
test:  gzipped FASTQ input can be counted and transformed to a histogram
test:  kmc_tools simple can build a tiny union database
test:  kmc_tools filter can write a tiny filtered FASTQ
```

During TAFFISH Hub indexing, this smoke metadata verifies that the published
image exposes the expected command surface, reports the pinned upstream
version, and can run minimal local k-mer counting and database manipulation
workflows. The checks are intentionally small and deterministic; they verify
the container and representative KMC functionality, not full performance or
scientific correctness for large datasets.

Each smoke command is self-contained because the public index runs every
`[smoke].test` entry in a fresh temporary container. No smoke entry depends on
files created by an earlier entry.

</details>

<details>
<summary>Maintainer Notes</summary>

Useful checks before publishing:

```sh
taf check
taf compile -- kmc
taf publish --release --dry-run
docker build -t ghcr.io/taffish/kmc:3.2.4-r1 -f docker/Dockerfile .
docker build --platform linux/amd64 -t ghcr.io/taffish/kmc:3.2.4-r1-amd64-test -f docker/Dockerfile .
docker build --platform linux/arm64 -t ghcr.io/taffish/kmc:3.2.4-r1-arm64-test -f docker/Dockerfile .
docker run --rm ghcr.io/taffish/kmc:3.2.4-r1 kmc
docker run --rm ghcr.io/taffish/kmc:3.2.4-r1 kmc_tools
```

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: GPL-3.0.

### Upstream

- Project: KMC
- Source: <https://github.com/refresh-bio/KMC>
- Release: <https://github.com/refresh-bio/KMC/releases/tag/v3.2.4>
- Upstream license: GPL-3.0
- Primary citation: Kokot et al. 2017, doi:10.1093/bioinformatics/btx304,
  PMID:28472236
- Additional citations: Deorowicz et al. 2015,
  doi:10.1093/bioinformatics/btv022, PMID:25609798; Deorowicz et al. 2013,
  doi:10.1186/1471-2105-14-160, PMID:23679007

### Packaging and third-party terms

The repository wrapper files are licensed under Apache-2.0. Upstream KMC is
distributed under GPL-3.0, and third-party components are distributed under
their own upstream licenses.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
