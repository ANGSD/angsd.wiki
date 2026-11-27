Many methods in ANGSD are based on genotype likelihoods, and ANGSD has 4 different genotype likelihood models implemented.

Genotype likelihoods and the four models are described in the [Bottom](#theory).

The SOAPsnp requires that a reference is supplied. Preferably the recalibration should only be performed on non-variable sites, so we recommend that the reference fasta should be modified such that all snp sites have an 'N'.

We also allow for output of the calculated genotype likelihoods in various formats that might be handy for some users.

- **NB the GATK model described and implemented in this program are the one described in the first GATK paper. This might be drastically different from the one used in the newer version of GATK.**

# Brief Overview
```
./angsd -GL
	-> angsd version: 0.567	 build(Dec  7 2013 14:56:25)
	-> Analysis helpbox/synopsis information:
---------------------
analysisEstLikes.cpp:
	-GL=0:
	1: SAMtools
	2: GATK
	3: SOAPsnp
	4: SYK
	-trim		0		(zero means no trimming)
	-tmpdir		angsd_tmpdir/	(used by SOAPsnp)
	-errors		(null)		(used by SYK)
	-minInd		0		(0 indicates no filtering)

Filedumping:
	-doGlf	0
	1: binary glf (10 log likes)	.glf.gz
	2: beagle likelihood file	.beagle.gz
	3: binary 3 times likelihood	.glf.gz
	4: text version (10 log likes)	.glf.gz
```
# Options
- **-GL [int]**
If your input is sequencing file you can estimate genotype likelhoods from the mapped reads. Four different methods are available.
1. SAMtools model
1. GATK model
1. SOAPsnp model
1. SYK model

- **NB**
When estimating GL with soapSNP we need to generate a calibration matrix. This is done automaticly if these doesn't exist. These are located in angsd_tmpdir/basenameNUM.count,angsd_tmpdir/basenameNUM.qual, and the read length is not allowed to exceed 256 base pairs.


- **-trim [int]**
This will discards [int] bases at both ends of the reads when calculating the genotype likelihoods.

- **-tmpdir [directoryPath]**
default is `angsd_tmpdir`. SOAPsnp generates a mismatch matrix for each BAM file and based on this mismatch matrix it calculates the type specific errors for each position in the read. So for each BAM file it generates two files, to avoid cluttering up the working directory you can specify a folder that should be used. SOAPsnp assumes that all reads have the same length, if this is not the case this model might not be suited (also true for other recalibration tools).

- **-errors [fileName]**
SYK model requires a file containing the type specific errors, as estimated from [-doError 1](Error-estimation). The SYK model works below a depth of 20000 per sample at a site, above it angsd stops with an error (remove such sites with e.g. **-setMaxDepthInd**).

- **-minInd [int]**
Discard the sites where we don't have data from **-minInd** individuals. If you have 100 individuals, and you only want to base your downstream analysis on the sites where you have data for at least half your samples then set **-minInd 50**.

## Filtering
See  [Input#BAM_files](Input#bamcram) for Bam specific filters.

# Examples
SAMtools and GATK likelihood are chosen simply with

```
./angsd -GL 1 #SAMtools
./angsd -GL 2 #GATK
```

SOAPsnp and SYK requires some extra arguments as shown below.
## SOAPsnp
First run through the bam files ones to generate the calibration matrix
```
./angsd -bam bam.filelist -GL 3 -out outfile -ref hg19.fa -minQ 0
#NB important to set -minQ to zero, ANGSD defaults to minQ 13
```

This first loop doesn't estimate anything else than the calibration matrix.

After this run the we can estimate the genotype likelihoods and any other further analysis we desire.

```
./angsd -bam bam.filelist -GL 3 -out outfile -doGlf 1
```

## SYK (Kim et al.)
```
./angsd -bam bam.filelist -GL 4 -out outfile -errors error.file -doCounts 1
```

This model is based on counts of bases and therefore needs [Alleles_counts](Allele-Counts) "-doCounts 1". The error file is one line of 16 values as outputted from -doError

# Output genotype likelihoods
- **-doGlf [int]**
Output the log genotype likelihoods to a file

- **0. don't output the genotype likelihoods (default)**

- **1.  binary all 10 log genotype likelihood **

- **2. beagle genotype likelihood format (use directly for imputation)**

- **3. beagle binary**

- **4. textoutput of all 10 log genotype likelihoods.**


## Binary
Glf file in binary doubles. All 10 genotype likelihoods are printed to a file. For each printed site there are 10*N doubles where N is the number of individuals. The order of the 10 genotypes are alphabetical AA AC AG AT CC CG CT GG GT TT. These are log scaled likelihood ratios to the most likely.

Pseudocode for parsing these files in **c/c++**.
```
FILE *fp = fopen(genotypelikelihood.bin,"r")
ind nInd = 5;
double gls[5*10];
fread(gls,sizeof(double),5*10,fp);
```

## Beagle format
Beagle haplotype imputation and be performed directly on genotype likelhoods. To generate beagle input file use

- **-doGlf 2**

In order to make this file the major and minor allele has the be inferred [-doMajorMinor](Major-Minor). It is also a good idea to only use the polymorphic sites.


### Example
In this example our input files are bam files. We use the samtools genotype likelihood methods. We use 10 threads. We infer the major and minor allele from the likelihoods and estimate the allele frequencies. We test for polymorphic sites and only outbut the ones with are likelhood ratio test statistic of minimum 24 (ca. p-value<1e-6).
```
./angsd -GL 1 -out genolike -nThreads 10 -doGlf 2 -doMajorMinor 1  -doMaf 2 -SNP_pval 1e-6 -bam bam.filelist
```

### Output
The above command generates the file genolike.beagle.gz that can be use as input for the beagle software

```
marker  allele1 allele2 Ind0    Ind0    Ind0    Ind1    Ind1    Ind1    Ind2    Ind2    Ind2    Ind3    Ind3    Ind3
1_14000023      1       0       0.941177        0.058822        0.000001        0.799685        0.199918        0.000397        0.666316        0.333155        0.000529
1_14000072      2       3       0.709983        0.177493        0.112525        0.941178        0.058822        0.000000        0.665554        0.332774        0.001672
1_14000113      0       2       0.855993        0.106996        0.037010        0.333333        0.333333        0.333333        0.799971        0.199989        0.000040
1_14000202      2       0       0.835380        0.104420        0.060201        0.799685        0.199918        0.000397        0.333333        0.333333        0.333333
...
```
Note that the above values sum to one per sites for each individuals. This is just a normalization of the genotype likelihoods in order to avoid underflow problems in the beagle software it does not mean that they are genotype probabilities.

- **column 1 (marker)**
the chromosome and position
- **column 2 (allele 1)**
the major allele codes as 0=A, 1=C, 2=G, 3=T
- **column 3 (allele 2)**
the minor allele codes as 0=A, 1=C, 2=G, 3=T
- **column 4 (Ind0)**
Genotype likelihood for the major/major genotype for the first individual
- **column 5 (Ind0)**
Genotype likelihood for the major/minor genotype for the first individual
- **column 6 (Ind0)**
Genotype likelihood for the minor/minor genotype for the first individual
- **column 7 (Ind1)**
Genotype likelihood for the major/major genotype for the second individual
...

## Simple Text Format
```
./angsd -GL 1 -bam bam.filelist -doGlf 4 -nInd 1
```
We use SAMtools genotype likelihoods from the first sample (**-nInd 1**) in the file list called **bam.filelist**.

Generates **angsdput.glf.gz**, which looks like:
```
1 13999965 -2.072327 -0.693156 -2.072327 -2.072327 0.000000 -0.693156 -0.693156 -2.072327 -2.072327 -2.072327
1 13999966 -2.072327 -2.072327 -0.693156 -2.072327 -2.072327 -0.693156 -2.072327 0.000000 -0.693156 -2.072327
1 13999967 0.000000 -0.693156 -0.693156 -0.693156 -2.072327 -2.072327 -2.072327 -2.072327 -2.072327 -2.072327
1 13999968 -2.072327 -2.072327 -0.693156 -2.072327 -2.072327 -0.693156 -2.072327 0.000000 -0.693156 -2.072327
1 13999969 0.000000 -0.693156 -0.693156 -0.693156 -2.072327 -2.072327 -2.072327 -2.072327 -2.072327 -2.072327
1 13999970 -2.072327 -2.072327 -2.072327 -0.693156 -2.072327 -2.072327 -0.693156 -2.072327 -0.693156 0.000000
```
First 2 columns are the genomic positions, and the final 10 values are the genotype likelihoods in the usual ordering.
# Which genotype likelihood model should I choose ?
It depends on the data. As shown on this example [Glcomparison](Glcomparison), there was a huge difference between **-GL 1** and **-GL 2** for older 1000genomes BAM files, but little difference for newer bam files.


# Theory
Genotype likelihoods are in this context the likelihood the data given a genotype. This is to be understood as we take all the information from our data for a specific position for a single individual, and we use this information to calculate the likelihood for our different genotypes. Since we assume diploid individuals it follows that we have 10 different genotypes.


| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| AA | AC | AG | AT | CC | CG | CT | GG | GT | TT |

And we write the genotype likelihood as

$$
L(G=\{A_1 ,A_2\}|D ) \propto Pr (D|G={A_1 ,A_2 } ),\qquad A_1 ,A_2 \in \{A,C,G,T\}.
$$

## GATK genotype likelihoods
In angsd we use the direct method of the first version of GATK (dragon). This is simply

$$
Pr(D|G=\{A_1,A_2\})=\prod_{i=1}^M Pr \left ( b_i|G=\{A_1,A_2\} \right) = \prod_{i=1}^M  (\frac{1}{2}Pr( b_i|A_1)  + \frac{1}{2}Pr( b_i|A_2)  )
$$

$$
Pr(b|A) =\left\{
  \begin{array}{lr}
    \frac{e}{3} & : b \neq A\\
   1-e & : b = A
  \end{array}
\right.
$$

where M is the sequencing depth $b_i$ is the observed base in read *i, e* is the probability of error calculated from the phredscaled qscore e.g. $e=10^{-q/10}$

## SAMtools genotype likelihoods
```
This subsection with SAMtools gl are preliminary
```
Define:


$$
fk_i = 0.83^i*0.97+0.03
$$

$$
lhet_{n,k} = \log  \frac{\binom{n}{k}}{2^n}
$$

$$
\beta_{n,k} = \frac{\beta_{n,k-1}}{\beta_{n,k-1}+\binom{n}{k}\cdot k \cdot log(prob(e))+(n-k)*log(1-prob(e))}
$$

## SOAPsnp genotype likelihoods
## SYK genotype likelihoods
