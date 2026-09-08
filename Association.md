Association can be performed using two approaches.
1. Based on testing differences in allele frequencies between cases and controls, using genotype likelihoods
1. Based on a generalized linear framework which also allows for quantitative traits and binary and for including additional covariates, using genotype posteriors.


We recommend that users don't perform association analysis on all sites, but limit the analysis to informative sites, and in the case of alignement data (BAM), we advise that users filter away the low mapping quality reads and the low qscore bases.

The filtering of the alignment data is described in [Input](Input), and filtering based on frequencies/polymorphic sites are described [here](Filters#allele-frequencies).

<details>
<summary>This can be done easily at the command line by adding the below commands</summary>

```
-minQ 20 -minMapQ 30 -SNP_pval 1e-6 #Use polymorphic sites with a p-value of 10^-6
-minQ 20 -minMapQ 30 -minMaf 0.05 #Use sites with a MAF >0.05
```
</details>

# Brief Overview
```
./angsd -doAsso
abcAsso.cpp:
        -doAsso 0
        1: Frequency Test (Known Major and Minor)
        2: Score Test
        4: Latent genotype model
        5: Score Test with latent genotype model - hybrid test
        6: Dosage regression
        7: Latent genotype model (wald test) - NOT PROPERLY TESTED YET!
  Frequency Test Options:
        -yBin           (null)  (File containing disease status)

  Score, Latent, Hybrid and Dosage Test Options:
        -yBin           (null)  (File containing disease status)
        -yCount         (null)  (File containing count phenotypes)
        -yQuant         (null)  (File containing phenotypes)
        -cov            (null)  (File containing additional covariates)
        -sampleFile             (null)  (.sample File containing phenotypes and covariates)
        -whichPhe       (null)  Select which phenotypes to analyse, write phenos comma seperated ('phe1,phe2,...'), only works with a .sample file
        -whichCov       (null)  Select which covariates to include, write covs comma seperated ('cov1,cov2,...'), only works with a .sample file
        -model  1
        1: Additive/Log-Additive (Default)
        2: Dominant
        3: Recessive

        -minHigh        10      (Require atleast minHigh number of high credible genotypes)
        -minCount       10      (Require this number of minor alleles, estimated from MAF)
        -assoThres      0.000001        Threshold for logistic regression
        -assoIter       100     Number of iterations for logistic regression
        -emThres        0.000100        Threshold for convergence of EM algorithm in doAsso 4 and 5
        -emIter 40      Number of max iterations for EM algorithm in doAsso 4 and 5

        -doPriming      1       Prime EM algorithm with dosage derived coefficients (0: no, 1: yes - default)

        -Pvalue 0       Prints a P-value instead of a likelihood ratio (0: no - default, 1: yes)

  Hybrid Test Options:
        -hybridThres            0.050000        (p-value value threshold for when to perform latent genotype model)
```

# Case control association using allele frequencies
To test for differences in the allele frequencies,  genotype likelihood needs to be provided or [estimated](Genotype-Likelihoods). The test is an implimentation of the likelihoods ratio test for differences between cases and controls described in details in [Kim2011](Kim2011).

- **-doAsso [int] **
**1**: The test is performed assuming the minor allele is known. <br>


- **-yBin [Filename]**
A file containing the case control status. 0 being the controls, 1 being the cases and -999 being missing phenotypes. The file should contain a single phenotype entry per line.

<details>
<summary>Example of cases control phenotype file</summary>

```
1
0
0
0
1
1
1
1
0
-999
1
0
0
0
0
1
```
</details>


## Example

create a large number of individuals by recycling the example files (500 individuals) and simulate some phentypes (case/control) using R

```
for i in `seq 1 50`;do cat bam.filelist>>large.filelist;done
Rscript -e "write.table(cbind(rbinom(500,1,0.5)),'pheno.ybin',row=F,col=F)"
```

```
./angsd -yBin pheno.ybin -doAsso 1 -GL 1 -out out -doMajorMinor 1 -doMaf 1 -SNP_pval 1e-6 -bam large.filelist -r 1: -P 5
```
Note that because you are reading 500 bam files it takes a little while


<details>
<summary>gunzip -c out.lrt0.gz | head</summary>

```
Chromosome	Position	Major	Minor	Frequency	LRT
1	14000003	G	A	0.057070	0.016684
1	14000013	G	A	0.067886	0.029014
1	14000019	G	T	0.052904	0.569061
1	14000023	C	A	0.073336	0.184060
1	14000053	T	C	0.038903	0.604695
1	14000170	C	T	0.050756	0.481033
1	14000176	G	A	0.053157	0.424910
1	14000200	C	A	0.085332	0.485030
1	14000202	G	A	0.257132	0.025047
```
</details>


The LRT is the likelihood ratio statistics which is chi square distributed with one degree of freedom. The P-value can also be obtained instead (by using -Pvalue 1). -Pvalue is accurate upto chisq values of 70, which is equvialent to P-values of 1.1102e-16.

## Dependency Chain
The method is based on estimating frequencies from genotype likelihoods. If alignment data has been supplied you need to specify the following.

1. [Genotype likelihood model (-GL)](Genotype-Likelihoods).
1. [Determine Major/Minor (-doMajorMinor)](Major-Minor).
1. [Maf estimator (-doMaf)](Allele-Frequencies).

If you have supplied genotype likelihood files as input for angsd you can skip 1.

# Score statistic
To perform the test in a generalized linear framework posterior genotype probabilities must be provided or [estimated](Genotype-calling). The approach is published here [skotte2012](Skotte2012).
- **-doAsso 2**

- **-yBin [Filename]**
A file containing the case control status. 0 being the controls, 1 being the cases and -999 being missing phenotypes.

<details>
<summary>Example of cases control phenotype file</summary>

```
1
0
0
0
1
1
1
1
0
-999
1
0
0
0
0
1
```
</details>

- **-yQuant [Filename]**
File containing the phenotype values.-999 being missing phenotypes. The file should contain a single phenotype entry per line.

<details>
<summary>Example of quantitative phenotype file</summary>

```
-999
2.06164722761138
-0.091935218675602
-0.287527686061831
-999
-999
-1.20996664036026
0.0188541092307412
-2.1122713873334
-999
-1.32920529536579
-1.10582299663753
-0.391773417823766
-0.501400984567535
-999
1.06014677976046
-1.10582299663753
-999
0.223156127557052
-0.189660869820135
```
</details>

- **-yCount [Filename]**
A file containing the count phenotype data, for doing poission based regression. -999 being missing phenotypes.


- **-cov [Filename]**
Files containing additional covariates in the analysis. Each lines should contain the additional covariates for a single individuals. Thus the number of lines should match the number of individuals and the number of coloums should match the number of additional covariates.


<details>
<summary>Example of covariate file</summary>

```
1 0 0 1
1 0.1 0 0
2 0 1 0
2 0 1 0
2 0.1 0 1
1 0 0 1
1 0.3 0 0
2 0 0 0
1 0 0 0
2 0.2 0 1
1 0 1 0
1 0 0 0
1 0.1 0 0
1 0 0 0
2 0 0 1
2 0 0 0
2 0 0 0
1 0 0 1
1 0.5 0 0
2 0 0 0
```
</details>

- **-minHigh [int]**
default = 10 <br>
This approach needs a certain amount of variability in the genotype probabilities. minHigh filters out sites that does not have at least [int] number of of homozygous major, heterozygous and homozygous minor genotypes. At least two of the three genotypes categories needs at least [int] individuals with a genotype probability above 0.9. This filter avoids the scenario where all individuals have genotypes with the same probability e.g. all are heterozygous with a high probability or all have 0.33333333 probability for all three genotypes.
- **-minCount [int] **
default = 10 <br>
The minimum expected minor alleles in the sample. This is the frequency multiplied by two times the number of individuals. Performing association on extremely low minor allele frequencies does not make sence.
- **-model [int]**
1. Additive/Log-additive for Linear/Logistic Regression (Default).
1. Dominant.
1. Recessive.
- **-fai [Filename]**
A fasta index file (.fai). For human data either on hg19 or hg38 one can just use the file, test/hg19.fa.fai that is in the ANGSD repository and is therefore downloaded when cloning ANGSD from its github. Otherwise the .fai file can be obtained by indexing the reference genome or by using the header of a bam file.
- **-sampleFile [Filename]**
A .sample File containing phenotypes and covariates for doing the analysis. It is the Oxford sample information file (.sample) format described [here](https://www.well.ox.ac.uk/~gav/qctool_v2/documentation/sample_file_formats.html).
- **-whichPhe [phe1,phe2,...]**
Use this option to select which phenotypes to analyse, write phenos comma seperated ('phe1,phe2,...'), only works with a .sample file.
- **-whichCov [cov1,cov2,...]**
Use this option to select which covariates to include, write covs comma seperated ('cov1,cov2,...'), only works with a .sample file.


## Example
create a large number of individuals by recycling the example files (500 individuals) and simulate some phentypes (case/control) using R

```
rm large.filelist
for i in `seq 1 50`;do cat bam.filelist>>large.filelist;done
Rscript -e "write.table(cbind(rbinom(500,1,0.5)),'pheno.ybin',row=F,col=F)"
Rscript -e "write.table(cbind(rnorm(500)),'pheno.yquant',row=F,col=F)"
Rscript -e "set.seed(1);write.table(cbind(rbinom(500,1,0.5),rnorm(500)),'cov.file',row=F,col=F)"
```


For cases control data for polymorphic sites (p-value < 1e-6)
```
./angsd -yBin pheno.ybin -doAsso 2 -GL 1 -doPost 1 -out out -doMajorMinor 1 -SNP_pval 1e-6 -doMaf 1 -bam large.filelist -P 5 -r 1:
```


For quantitative traits (normal distributed errors)  for polymorphic sites (p-value < 1e-6) and additional covariates
```
./angsd -yQuant pheno.yquant -doAsso 2 -cov cov.file -GL 1 -doPost 1 -out out -doMajorMinor 1 -SNP_pval 1e-6 -doMaf 1  -bam large.filelist -P 5  -r 1:
```


## Example with imputation (using BEAGLE)

First the polymorphic sites to be analysed needs to be selected (-doMaf 1 -SNP_pval -doMajorMinor) and the genotype likelihoods estimated (-GL 1) for use in [the Beagle software](http://faculty.washington.edu/browning/beagle/beagle.html) (-doGlf 2).

```
./angsd -GL 1 -out input -doMajorMinor 1 -SNP_pval 1e-6 -doMaf 1  -bam large.filelist -P 5  -r 1: -doGlf 2
```

Perform the imputation

```
java -Xmx15000m -jar beagle.jar like=input.beagle.gz out=beagleOut
```

the reference fai can be obtained by indexing the reference genome or by using a bam files header
```
samtools view -H  bams/smallNA11830.mapped.ILLUMINA.bwa.CEU.low_coverage.20111114.bam | grep SN |cut -f2,3 | sed 's/SN\://g' |  sed 's/LN\://g' > ref.fai
```

The association can then be performed on the genotype probabilities using the score statistics
```
./angsd -doMaf 4 -beagle beagleOut.impute.beagle.gz.gprobs.gz -fai ref.fai  -yBin pheno.ybin -doAsso 2
```

## Dependency Chain
The method is based on genotype probabilities. If alignment data has been supplied you need to specify the following.

1. [Genotype likelihood model (-GL)](Genotype-Likelihoods).
1. [Determine Major/Minor (-doMajorMinor)](Major-Minor).
1. [Maf estimator (-doMaf)](Allele-Frequencies).
1. [Calculate posterior genotype probability (-doPost)](Genotype-calling). If you use the score statistics -doAsso 2 then calculate the posterior using the allele frequency as prior (-doPost 1).

If you have supplied genotype likelihoods for angsd, then you should skip 1.<br>

If you have supplied genotype probabilities (as beagle output format), there are no dependencies.

# Latent genotype model (EM algorithm)
To perform the test in a generalized linear framework posterior genotype probabilities must be provided or [estimated](Genotype-calling). The approach is employing an EM algorithm where the genotype is the introduced as a latent variable and then the likelihood is maximised using weighted least squares regression, similar to the approach in asaMap.
- **-doAsso 4**

Otherwise works exactly like the Score Test, the only thing that has to be changed is the -doAsso flag.
This method has an advantage in that effect sizes are estimated and reported.


## Example with genotype probabilities

It can be run thus, with a binary phenotype (can also be used for a quantitative phenotype with the -yQuant flag):
```
./angsd -doMaf 4 -beagle beagleOut.impute.beagle.gz.gprobs.gz -fai ref.fai  -yBin pheno.ybin -doAsso 4
```


# Hybrid model (Score Test + EM algorithm)
To perform the test in a generalized linear framework posterior genotype probabilities must be provided or [estimated](Genotype-calling). The approach is employing the score test first, and then if the chi-square test statistic is below a certain threshold, also apply the latent genotype model, thereby getting the effect size. The idea behind this, is that the score test is faster, as we do need to apply the EM algorithm, however using the EM algorithm gives us an effect size.
- **-doAsso 5**
- **-hybridThres 0.05        (p-value threshold for when to perform latent genotype)**

Otherwise works exactly like the score test + latent genotype model, the only thing that has to be changed is the -doAsso flag.
This method has an advantage in that effect sizes are estimated and reported.

## Example with genotype probabilities

It can be run thus, with a binary phenotype (can also be used for a quantitative phenotype with the -yQuant flag):
```
./angsd -doMaf 4 -beagle beagleOut.impute.beagle.gz.gprobs.gz -fai ref.fai  -yBin pheno.ybin -doAsso 5
```

# Dosage model
To perform the test in a generalized linear framework posterior genotype probabilities must be provided or [estimated](Genotype-calling). The approach is calculating the dosage or the expected genotype from the genotype probabilities, using the following formula:

E[G|X] = p(G=1|X) + 2*p(G=2|X)

And then doing a normal linear/logistic model with the dosages as the tested variable. This approach is almost as fast as the score test and effect sizes are also estimated.

- **-doAsso 6**

Otherwise works exactly like the score test + latent genotype model, the only thing that has to be changed is the -doAsso flag.
This method has an advantage in that effect sizes are estimated and reported.

# Input File Formats
All -doAsso methods can now be run with genotype probabilities stored in either a BEAGLE file https://faculty.washington.edu/browning/beagle/beagle_3.3.2_31Oct11.pdf, a BGEN file https://www.well.ox.ac.uk/~gav/bgen_format/ or a BCF/VCF file https://samtools.github.io/hts-specs/VCFv4.2.pdf.
## BEAGLE files
The BEAGLE files can be run with a binary, a count or a quantive phenotype and also with covariates. An example of a command with a binary phenotype:
```
./angsd -doMaf 4 -beagle test/assotest/test.beagle -yBin test/assotest/testBin.phe -doAsso 4 -cov test.cov -out test.res -fai test/hg19.fa.fai
```
And with a count phenotype (using Poisson regression):
```
./angsd -doMaf 4 -beagle test/assotest/test.beagle -yCount test/assotest/testCount.phe -doAsso 4 -cov test.cov -out test.res -fai test/hg19.fa.fai
```
And with a quantitative phenotype (using normal linear regression):
```
./angsd -doMaf 4 -beagle test/assotest/test.beagle -yQuant test/assotest/testQuant.phe -doAsso 4 -cov test.cov -out test.res -fai test/hg19.fa.fai
```
## BGEN files
The BGENfiles can be run with a binary, a count or a quantitative phenotype and also with covariates. Both ZLIB and ZSTD compression is supported, however one needs to add a FLAG when compiling with ZSTD (also one has to have the ZSTD library installed).
```
make HTSSRC=../htslib/ WITH_ZSTD=1
```
Also it is made according to v1.3 of the BGEN file format and only the recommended layout 2 is supported. It can also be run with a .sample file https://www.well.ox.ac.uk/~gav/qctool/documentation/sample_file_formats.html with both the phenotype and covariates. An example of a command with a binary phenotype:
```
./angsd -doMaf 4 -bgen test/assotest/test.bgen -sampleFile test/assotest/test.sample -doAsso 4 -out test.res -fai test/hg19.fa.fai
```
The column type line in the .sample will decide if a binary or normal regression model will be run, depending on the type of the phenotype (binary or quantitative).

## BCF/VCF files
The BCF/VCF files can be run with genotype probabilities, specified with the "GP" genotype field, as specified in the VCF manual. It can be run with a binary, a count or a quantitative phenotype and also with covariates. This file format does not need a .fai file. An example of a command with a binary phenotype:
```
./angsd -doMaf 4 -vcf-gp test/assotest/test.vcf -yBin test/assotest/testBin.phe -doAsso 4 -cov test.cov -out test.res
```
And with a count phenotype (using Poisson regression):
```
./angsd -doMaf 4 -vcf-gp test/assotest/test.vcf -yCount test/assotest/testCount.phe -doAsso 4 -cov test.cov -out test.res
```
And with a quantitative phenotype (using normal linear regression):
```
./angsd -doMaf 4 -vcf-gp test/assotest/test.vcf -yQuant test/assotest/testQuant.phe -doAsso 4 -cov test.cov -out test.res
```

# Output
## Output format
The output from the association analysis is a list of files called **prefix.lrt**. These are tab separated plain text files, with nine columns.

| Chromosome | Position | Major | Minor | Frequency | N* | LRT (or P) | beta^ | SE^ | highHe* | highHo* | emIter~ |
|---|---|---|---|---|---|---|---|---|---|---|---|

***** Indicates that these columns are only used for the score test, latent genotype model, hybrid model and dosage model.
**^** Indicates that these columns are only used for the latent genotype model, hybrid model and dosage model.
**~** Indicates that these columns are only used for the latent genotype model and hybrid model.

| Field | Description |
|---|---|
| **Chromosome** | Chromosome. |
| **Position** | Physical Position. |
| **Major** | The Major allele as determined by [-doMajorMinor](Major-Minor). If posterior genotype files has been supplied as input, this column is not defined. |
| **Minor** | The Minor allele as determined by [-doMajorMinor](Major-Minor). If posterior genotype files has been supplied as input, this column is not defined. |
| **Frequency** | The Minor allele frequency as determined by [-doMaf](Allele-Frequencies). |
| **N*** | Number of individuals. That is the number of samples that have both sequencing data and phenotypic data. |
| **LRT (or P)** | The likelihood ratio statistic. This statistic is chi square distributed with one degree of freedom. Sites that fails one of the filters are given the value -999.000000. The P-value can also be obtained instead (by using -Pvalue 1), this column will have "P" as its column name the. |
| **beta** | The estimated effect size. Sites that fails one of the filters are given the value nan. |
| **SE** | The estimated standard error. Sites that fails one of the filters are given the value nan. |
| **high_WT/HE/HO*** | Number of individuals with a WE/HE/HO genotype posterior probability above 0.9. WT=major/major,HE=major/minor,HO=minor/minor. |
| **emIter~** | Number of iterations of EM algorithm for maximising likelihood. |


Example without effect sizes (beta):
```
Chromosome	Position	Major	Minor	Frequency	N	LRT	high_WT/HE/HO
1	14000023	C	A	0.052976	330	2.863582	250/10/0
1	14000072	G	T	0.020555	330	1.864555	320/10/0
1	14000113	A	G	0.019543	330	0.074985	320/10/0
1	14000202	G	A	0.270106	330	0.181530	50/90/0
1	14000375	T	C	0.020471	330	1.845881	320/10/0
1	14000851	T	C	0.016849	330	0.694058	320/10/0
1	14000873	G	A	0.305990	330	0.684507	140/60/10
1	14001008	T	C	0.018434	330	0.031631	320/10/0
1	14001018	T	C	0.296051	330	0.761196	110/40/10
```
<!--=Citations=
For **-doAsso 1' and **-doAsso 3'
{{:Skotte2012}}
-->

## Example with genotype probabilities

It can be run thus, with a binary phenotype (can also be used for a quantitative phenotype with the -yQuant flag):
```
./angsd -doMaf 4 -beagle beagleOut.impute.beagle.gz.gprobs.gz -fai ref.fai  -yBin pheno.ybin -doAsso 6
```

## Printing mafs files

By default, -doAsso does not print the mafs file. To print the mafs file, use -forceMaf 1.

```
	-forceMaf	0	(Write .mafs file when running -doAsso (by default does not output .mafs file with -doAsso))
```

# Problems with inflation of p-values


You can evaluate the behavior of the tests by making a QQ plot of the LRT or P-values. There are several reasons why it might show signs of inflation
- **-doPost (when using doAsso 2, 4, 5 or 6 without the use of posterior input -beagle**
if you estimate the posterior genotype probability using a uniform prior (-doPost 2) then small differences in depth between sample will inflate the test statistics (see [Skotte2012](Skotte2012)). Use the allele frequency as a prior (-doPost 1)
- **-minCount/-minHigh**
If you set this too low then it will results in inflation of the test statistics.
- **-yQuant (when using -doAsso 2, 4, 5 or 6 with a quantitative trait)**
If your trait is not continues or the distribution of the trait is skewed or has outliers then you will get inflation of p-values. Same rules apply as for a standard regression. Consider transforming you trait into a normal distribution
- **Population structure**
If you have population structure then you will have to adjust for it in the regression model (-doAssso 2, 4, 5 or 6). Consider using NGSadmix or PCAngsd and use the results as covariates. Note that the model will still have some issues because it uses the allele frequency as a prior. For the adventurous you can use PCAngsd or NGSadmix to estimate the individual allele frequencies and calculate your own genotype probabilities that take structure into account. These can then be used in angsd using the -beagle input format.
- **low N**
Usually a GWAS is performed on thousands of samples and we have only tested the use of the score statistics on hundreds of samples. If you have a low number of samples then try to figure out what minor allele frequency you would need in order to have some power. Also be careful with reducing -minCount/-minHigh.
