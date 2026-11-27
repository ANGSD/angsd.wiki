Many method assume that polymorphic sites are diallelic. For these methods one needs to define what is the major and minor allele. We allow the major and minor to be determined from either the counts of nucleotides, based on genotype likelihoods, specified by the ancestral/reference or even force both major minor to specific [bases](Sites), which can be useful if you compare with HapMap data etc.

# Brief Overview
```
	-> angsd version: 0.910-19-g8b9b43a-dirty (htslib: 1.2.1-251-g2072527) build(Dec  4 2015 11:37:02)
	-> Analysis helpbox/synopsis information:
	-> Command:
./angsd -domajorminor 	-> Fri Dec  4 13:56:10 2015
-------------------
abcMajorMinor.cpp:
	-doMajorMinor	0
	1: Infer major and minor from GL
	2: Infer major and minor from allele counts
	3: use major and minor from a file (requires -sites file.txt)
	4: Use reference allele as major (requires -ref)
	5: Use ancestral allele as major (requires -anc)
	6: Use EBD for major and minor (requires read data)
	7: Use EBD for minor (Major is ref) (requires -ref and read data, (similar to SAMtools))
	-rmTrans: remove transitions 0
	-skipTriallelic	0
```

# Details
## From genotype likelihood data
- **-doMajorMinor 1**

From input for either sequencing data like bam files or from genotype likelihood data like glfv3 the major and minor allele can be inferred directly from likelihoods. We use a maximum likelihood approach to choose the major and minor alleles. Details of the method can be found in the theory section of this page and for citation use this publication [Skotte2012](Skotte2012) and is briefly described [here](#theory).

## From counts of data
- **-doMajorMinor 2**
If you input sequencing data like the bam format you can choose to infer the major and minor allele by picking the two most frequently observed bases across individuals. This is the approach from here: [citation](Li2010).


## Pre specified Major and Minor
Using the [-sites](Sites) option the major and minor allele can be predefined for the desired sites. The is very useful when comparing with other data sources e.g. SNP chips where the major and minor allele is known.
- **-doMajorMinor 3**
- **-sites [filename]**

## Pre specified Major using a reference
You can force the major allele according to the reference states if you have defined those **-ref**. The minor allele will be inferred based on the genotype likelihood (see do major minor 1). This is the approach used by both GATK and Samtools
- **-doMajorMinor 4**
- **-ref [fasta.fa]**

## Pre specified Major using the ancestral state
You can force the major allelel according to your ancestral states if you have defined those **-anc**. The minor allele will be inferred based on the genotype likelihood (see do major minor 1)
- **-doMajorMinor 5**
- **-anc [fasta.fa]**

## From the base qualities (EBD)
For BAM/CRAM or pileup input the major and minor can be chosen from the base qualities, as done by bcftools mpileup: for each individual the qualities of each base (capped by the mapping quality, between 4 and 63) are divided by the total of the individual, and summed over the individuals. N bases are not used.
- **-doMajorMinor 6** the two bases with the largest sums are the major and minor.
- **-doMajorMinor 7** the reference is the major (needs **-ref**, sites where it is N are removed) and the minor is the other base with the largest sum.

# Theory
Assuming that the considered site is diallelic, we infer those two alleles using the genotype likelihoods. Let $\{M,m\}$ denote the two possible alleles at the diallelic site, then the maximum likelihood estimate of this pair is found using the likelihood function

$$
P(D|\{m,M\}) =   \prod_i P(D_i|\{m,M\})
 =\prod_i \sum_{A_1,A_2 \in \{m,M\}} P(D_i|G=A_1A_2)p(G=A_1A_2|\{m,M\}),
$$

where $P(D_i|G=A_1A_2)$ is the genotype likelihood. We then assume that the two alleles within an individual are independent and randomly drawn from the set $\{m,M\}$ with equal probability, ignoring the fact that the two alleles at a diallelic site are not observed equally frequent. This gives us $p(G=A_1A_2|\{m,M\})=1/4$ for all four possible combinations of $A_1,A_2 \in \{m,M\}$. Therefore we estimate the two possible alleles at the diallelic site by

$$
argmax_{\{m,M\}}\prod_i \sum_{A_1,A_2 \in \{m,M\}} P(D_i|G=A_1A_2)p(G=A_1A_2|\{m,M\}).
$$

To infer which of these two alleles is the minor allele, we estimate the allele frequencies (only one iteration of the EM algorithm is needed if the starting point is frequencies of 0.5).

This is the approach described in [Skotte2012](Skotte2012).
