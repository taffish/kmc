taf-kmc 3.2.4-r1

TAFFISH wrapper for KMC, the fast disk-based k-mer counter and KMC database
manipulation toolkit.

Usage:
  taf-kmc [TAF-APP-OPTION]
  taf-kmc [KMC-CMD] [KMC-ARGS...]
  taf-kmc [KMC-OPTION] [KMC-ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Upstream option calls:
  taf-kmc -- --help
  taf-kmc -k27 reads.fq sample_k27 kmc_tmp

Upstream commands:
  taf-kmc kmc
  taf-kmc kmc -k27 -m24 -t8 -ci2 reads.fq sample_k27 kmc_tmp
  taf-kmc kmc -fa -k31 -m32 -t16 genome.fa genome_k31 kmc_tmp
  taf-kmc kmc_tools transform sample_k27 dump sample_k27.txt
  taf-kmc kmc_tools transform sample_k27 histogram sample_k27.hist.txt
  taf-kmc kmc_tools simple sample_a sample_b union sample_union
  taf-kmc kmc_tools simple sample_a sample_b intersect sample_intersect
  taf-kmc kmc_tools filter sample_k27 reads.fq -ci0.5 filtered.fq
  taf-kmc kmc_dump sample_k27 sample_k27.legacy.txt

Common KMC options:
  -k<len>           k-mer length, 1 to 256; default 25
  -m<size>          maximum RAM in GB; upstream minimum is 2 GB
  -sm               strict memory mode
  -t<value>         total number of threads
  -ci<value>        exclude k-mers with count below value; default 2
  -cx<value>        exclude k-mers with count above value
  -cs<value>        maximal counter value
  -b                do not canonicalize k-mers
  -r                RAM-only mode
  -f<a/q/m/bam/kmc> input type: FASTA, FASTQ, multi-FASTA, BAM, or KMC
  -fa               FASTA input shorthand
  -fq               FASTQ input shorthand
  -fbam             BAM input shorthand
  -o<kmc/kff>       output database format, default KMC
  -j<file>          write execution summary in JSON format
  -hp               hide percentage progress

Common kmc_tools operations:
  transform         dump, histogram, reduce, compact, sort, or set_counts
  simple            set operations on two KMC databases
  complex           set operations on more than two KMC databases
  filter            filter FASTQ/FASTA reads by k-mer content

Notes:
  - This command runs KMC inside the TAFFISH container image.
  - The clearest command-mode form is taf-kmc kmc ... for counting and
    taf-kmc kmc_tools ... for database operations.
  - taf-kmc --help and taf-kmc --version are handled by the TAFFISH wrapper.
    Use taf-kmc kmc, taf-kmc kmc_tools, or taf-kmc kmc_dump for upstream help
    and version text.
  - If the first argument is a KMC option, taf-kmc forwards it to the default
    kmc command, so taf-kmc -k27 reads.fq sample_k27 kmc_tmp also works.
  - KMC output is a pair of files: <database>.kmc_pre and <database>.kmc_suf.
  - The final positional argument to kmc is a writable temporary directory.
    KMC can create many temporary files there, so choose a location with enough
    space.
  - Upstream KMC defaults to -ci2, so singleton k-mers are excluded unless you
    set -ci1.
  - Upstream KMC accepts gzipped FASTQ/FASTA input directly.
  - kmc_dump is included for compatibility but upstream marks it deprecated;
    prefer kmc_tools transform <db> dump <file> for new work.
  - The image keeps libkmc_core.a and kmc_runner.h for the C++ KMC API.
  - The experimental upstream py_kmc_api Python wrapper is not bundled.
  - Input and output paths should be accessible from the current working
    directory or from mounted user paths.

Container:
  image: ghcr.io/taffish/kmc:3.2.4-r1
  supported backends: apptainer, podman, docker
  supported platforms: linux/amd64, linux/arm64

Upstream:
  project: KMC
  source:  https://github.com/refresh-bio/KMC
  release: https://github.com/refresh-bio/KMC/releases/tag/v3.2.4
  license: GPL-3.0
  citation: Kokot et al. 2017, doi:10.1093/bioinformatics/btx304, PMID:28472236
