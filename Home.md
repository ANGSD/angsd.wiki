# ANGSD: Analysis of Next Generation Sequencing Data

ANGSD is a software for analyzing next generation sequencing data. The software can handle a number of different input types from mapped reads to imputed genotype probabilities. Most methods take genotype uncertainty into account instead of basing the analysis on called genotypes. This is especially useful for low and medium depth data. The software is written in C++ and has been used on large sample sizes.

This program is not for manipulating BAM/CRAM files, but solely a tool to perform various kinds of analysis. We recommend the excellent program [SAMtools](http://samtools.sourceforge.net/) for outputting and modifying bamfiles.

ANGSD is also on github: https://github.com/ANGSD/angsd
## Overview of input and intermediary data
The input and intermediary data structures of angsd.

```mermaid
flowchart LR
    n1["sequence data"]
    n2["genotype<br/>likelihoods"]
    n3["genotype<br/>probabilities"]
    n4["sequence files<br/>bam files<br/>SOAP files"]
    n5["glf files<br/>glfv3<br/>soapSNP"]
    n6["genotype prob<br/>beagle output"]
    n1 --> n2
    n2 --> n3
    n4 --> n1
    n5 --> n2
    n6 --> n3
    style n4 fill:#ffe0b2,stroke:#e65100
    style n5 fill:#ffe0b2,stroke:#e65100
    style n6 fill:#ffe0b2,stroke:#e65100
```

## Analysis from sequencing data
```mermaid
flowchart TD
    n1["sequence data"]
    n2["output<br/>summary stats<br/>phat estimates<br/>error estimates"]
    n1 --> n2
    style n2 fill:#bbdefb,stroke:#0d47a1
```

## Analysis from genotype likelihoods

```mermaid
flowchart TD
    n1["genotype<br/>likelihoods"]
    n2["output<br/>glf files<br/>beagle files<br/>MAF estimates<br/>MAF associations<br/>SNP Calling<br/>realSFS<br/>error estimates<br/>Inbreeding"]
    n1 --> n2
    style n2 fill:#bbdefb,stroke:#0d47a1
```


## Analysis from genotype probabilities
```mermaid
flowchart TD
    n1["genotype<br/>probabilities"]
    n2["output<br/>genotype calling<br/>MAF estimates<br/>associations<br/>SFS"]
    n1 --> n2
    style n2 fill:#bbdefb,stroke:#0d47a1
```


# Synopsis
```
./angsd [OPTIONS]
```

example of allele frequency estimated from genotype likelihoods with bam files as input using 10 threads

```
./angsd -out outFileName -bam bam.filelist -GL 1 -doMaf 1 -doMajorMinor 1 -nThreads 10
```

# Platform
The program is developed on tested on a Linux system with gcc compiler. It compiles on OSX with clang, but OSX is not really that tested.
