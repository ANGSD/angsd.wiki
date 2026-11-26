ANGSD currently supports various input formats


```mermaid
flowchart LR
    n1["sequence data<br/>BAM<br/>CRAM<br/>mpileup"]
    n2["genotype<br/>likelihoods<br/>VCF<br/>GLF<br/>beagle"]
    n3["genotype<br/>probability<br/>beagle"]
    n1 --- n2
    n2 --- n3
    style n1 fill:#ffe0b2,stroke:#e65100
    style n2 fill:#ffe0b2,stroke:#e65100
    style n3 fill:#ffe0b2,stroke:#e65100
```

Below is a short description of those we believe is of most use. Note that CRAM files are used interchangeably as BAM files. So use -bam for supplying both a CRAM list or BAM list or both.


# Sequence data (BAM/CRAM/mpileup)
## BAM/CRAM

ANGSD accepts BAM/CRAM files for mapped sequences and both are handled using the same -bam option. For information on the file specification and file creation see the samtools website http://samtools.sourceforge.net/. These are required do be sorted according to reference (`samtools sort`). A file that is not sorted by position stops angsd with an error that names the file and the read that is out of order; older versions could put reads on the wrong chromosome without a message. A truncated or damaged BAM/CRAM also stops with an error, and with `-r`/`-rf` every file needs an index (`samtools index`). To see the options for BAM/CRAM use the command:


<details>
<summary>./angsd -bam</summary>

```
	-> angsd version: 0.910-14-g5e2711f (htslib: 1.2.1-252-ga2656aa) build(Dec  4 2015 10:40:24)
	-> Analysis helpbox/synopsis information:
	-> Command:
./angsd -bam
	-> angsd version: 0.910-14-g5e2711f (htslib: 1.2.1-252-ga2656aa) build(Dec  4 2015 10:40:28)
	-> Fri Dec  4 10:43:27 2015
---------------
parseArgs_bambi.cpp: bam reader:
	-r		(null)	Supply a single region in commandline (see examples below)
	-rf		(null)	Supply multiple regions in a file (see examples below)
	-remove_bads	1	Discard 'bad' reads, (flag >=256)
	-uniqueOnly	0	Discards reads that doesn't map uniquely
	-show		0	Mimic 'samtools mpileup' also supply -ref fasta for printing reference column
	-minMapQ	0	Discard reads with mapping quality below
	-minQ		13	Discard bases with base quality below
	-trim		0	Number of based to discard at both ends of the reads
	-only_proper_pairs	1	Only use reads where the mate could be mapped
	-C		0	adjust mapQ for excessive mismatches (as SAMtools), supply -ref
	-baq		0	adjust qscores around indels (as SAMtools), supply -ref
	-if		2	include flags for each read
	-df		4	discard flags for each read
	-checkBamHeaders	1	Exit if difference in BAM headers
	-doCheck	1	Keep going even if datafile is not suffixed with .bam/.cram
	-downSample	0.000000	Downsample to the fraction of original data
	-minChunkSize	250	Minimum size of chunk sent to analyses

Examples for region specification:
		chr:		Use entire chromosome: chr
		chr:start-	Use region from start to end of chr
		chr:-stop	Use region from beginning of chromosome: chr to stop
		chr:start-stop	Use region from start to stop from chromosome: chr
		chr:site	Use single site on chromosome: chr
Will include read if:
	includeflag:[2] (beta)each segment properly aligned according to the aligner,
Will discard read if:
	discardflag:[4] (beta)segment unmapped,
```
</details>


### Example
Example of estimating allele frequencies from bam files

```
./angsd -out out -doMaf 2 -bam bam.filelist -doMajorMinor 1 -GL 1 -P 5
```

### Arguments


- **-bam [filelist]**
- **-b [filelist]**

The filelist is a file containing the full path for each bam file with one filename per row.


<details>
<summary>filelist with 6 individuals</summary>

```
/home/software/angsd/test/smallBam/smallNA12763.bam
/home/software/angsd/test/smallBam/smallNA11830.bam
/home/software/angsd/test/smallBam/smallNA12004.bam
/home/software/angsd/test/smallBam/smallNA06985.bam
/home/software/angsd/test/smallBam/smallNA11993.bam
/home/software/angsd/test/smallBam/smallNA12761.bam
```
</details>


- **-r [region]**
Specify a region with in a chromosome using the syntax [chr]:[start-stop]. examples
 chr1:1-10000             \\ first 10000 based for chr1
 chr2:50000-              \\chr2 but exclude the first 50000 bases
 chr11:1-                 \\all of chr11
 chr11:                   \\all of chr11
 chr7:123456              \\position 123456 of chr7
- **-rf [region file] **
Specify multiple regions in a file using the same syntax as -r

-r and -rf need an index (.bai/.csi/.crai) for every file. angsd stops with exit code 1 when an index is missing or when a region has a chromosome that is not in the files.
- **-remove_bads [int]=1**
Same as  the samtools flags -x which removes read with a flag above 255 (not primary, failure and duplicate reads).  0 no , 1 remove (default).
- **-uniqueOnly [int]=0**
Remove reads that have multiple best hits. 0 no (default), 1 remove. This uses the X0 tag (number of best hits) written by e.g. bwa aln. Reads without an X0 tag are kept, and angsd gives a warning.
- **-minMapQ [int]=0**
Minimum mapQ quality.
- **-trim [int]=0**
Number of bases to remove from both ends of the read.
- **-only_proper_pairs [int]=1**
Include only reads flagged as properly paired by the aligner (flag 2).  1: include only proper (default), 0: use all reads. Single end reads are always kept. If your aligner doesn't set the proper pair flag, all paired reads are removed, so use -only_proper_pairs 0.
- **-C [int] =0**
Adjust mapQ for excessive mismatches (as SAMtools), supply -ref.
- **-baq [int]=0**
Perform BAQ computation, remember to cite the[| BAQ paper](http://bioinformatics.oxfordjournals.org/content/early/2011/02/13/bioinformatics.btr076) for this.
0: No BAQ calcualtion

1:normal BAQ (same as default in SAMtools).
2:extended BAQ (same as default in SAMtools).

- **-redo-baq=0**
if zero then it will use the existing record

You will need to supply your reference (-ref) for BAQ options.
- **-checkBamHeaders [int]=1**
Exits if the headers are not compatible for all files. 0 no , 1 remove (default). Not performing this check is not advisable
- **-downSample [float]=0**
Randomly remove reads to downsample your data. 0.25 will on average keep 25% of the reads
- **-setMinChunkSize [int]=250**
Minimum number of sites to read in before starting to analyze - larger number will use more RAM

### Read counts
At the end of a run angsd writes how many reads were read, how many were used after the read filters, and how many each filter removed (only the filters that removed reads), to stderr and to the .arg file:
```
	-> Total number of reads read: 660
	-> Number of reads used after the read filters: 424
		236 removed by -minMapQ/-C
	-> Total number of sites analyzed: 139
```
The counts are for unmapped reads, duplicates and reads without aligned bases (always removed), +RG/+LB, -downSample, -remove_bads, -only_proper_pairs, -uniqueOnly and -minMapQ/-C. If no reads were used and some were removed by -only_proper_pairs, angsd says to use -only_proper_pairs 0.

The .arg file is written at the start of the run, so the options can be checked while angsd is running.

## Pileup files
Pileup files are the output files that are generated by SAMtools mpileup.

<details>
<summary>../angsd/angsd -pileup</summary>

```
	-> angsd version: 0.910-20-g553b991 (htslib: 1.2.1-192-ge7e2b3d) build(Dec  4 2015 12:17:14)
	-> Analysis helpbox/synopsis information:
	-> Command:
../angsd/angsd -pileup 	-> Fri Dec  4 12:17:53 2015
----------------
multiReader.cpp:
	-nLines	50	(Number of lines to read)
	-bpl	33554432 (bytesPerLine)
	-beagle	(null)	(Beagle Filename (can be .gz))
	-vcf-GL	(null)	(vcf Filename (can be .gz))
	-vcf-GP	(null)	(vcf Filename (can be .gz))
	-glf	(null)	(glf Filename (can be .gz))
	-pileup	(null)	(pileup Filename (can be .gz))
	-intName 1	(Assume First column is chr_position)
	-isSim	0	(Simulated data assumes ancestral is A)
	-nInd	0		(Number of individuals)
	-minQ	13	(minimum base quality; only used in pileupreader)
----------------
multiReader.cpp:
```
</details>


### Example


```
./angsd -pileup sam.mpileup -nInd 10 -fai hg19.fa.gz.fai
```

### Arguments

- **-pileup [filename]**
name of the pileup file.

<details>
<summary>A pileup file</summary>

```
1	13999999	N	3	ggg	I<B	2	Gg	FF	2	Gg	F7	6	ggGgGg	DBA@=2
1	14000000	N	3	ggg	8EG	2	Gg	BF	1	G	B	7	ggGgGgg	C>B=?:<
1	14000001	N	2	gg	<@	2	Gg	AC	2	Gg	:<	7	ggGgGgg	DBB?832
1	14000002	N	0			2	Cc	C1	1	C	B	7	ccCcCcc	=;A7485
1	14000003	N	2	gg	</	2	Gg	<I	2	Gg	</	7	ggGgGgg	C<;A84.
1	14000004	N	3	aaa	6C=	2	Aa	A9	2	Aa	BB	7	aaAaAaa	CBA7951
1	14000005	N	2	cc	4;	2	Cc	CC	2	Cc	@@	7	ccCcCcc	CBAB930
1	14000006	N	3	aaa	A9>	2	Aa	E<	2	Aa	;C	7	aa$AaAaa	D>BC6;:
1	14000007	N	3	ggg	43>	2	Gg	BI	2	Gg	D@	6	gGgGgg	BB?A.7
1	14000008	N	3	aaa	776	3	Aa^/A	:<?	2	Aa	BC	6	aAaAaa	D>C;:5
1	14000009	N	2	gg	96	3	GgG	BFD	2	Gg	A<	6	gGgGgg	CCA882
1	14000010	N	2	cc	54	3	CcC	>;A	2	Cc	A:	4	cCcC	=A69
1	14000011	N	2	gg	:0	3	GgG	9I<	2	Gg	<A	6	gGgGgg	C6A864
1	14000012	N	3	aaa	>F?	3	AaA	?<?	2	Aa	BC	5	aAaAa	D>B99
1	14000013	N	3	ggg	2==	3	GgG	AHD	2	Gg	EA	6	gGgGgg	C;A@63
1	14000014	N	3	aaa	8.6	3	AaA	?8A	2	Aa	2C	6	aAaAaa	C3A88<
1	14000015	N	2	cc	CD	3	CcC	CEB	2	Cc	?=	6	cCcCcc	D4<:=<
1	14000016	N	1	t	5	3	TtT	BGC	2	Tt	C@	6	tT$tTtt	C38A9>
1	14000017	N	3	ccc	17J	3	CcC	BB3	2	Cc	B7	5	ccCcc	D::B?
1	14000018	N	3	ccc	.:.	3	CcC	B:B	2	Cc	2;	5	ccCcc	<9956
```
</details>


- **-nInd [int]**
Number of individuals must be specified.
- **-fai [filename]**
The index to the reference genome.
- **-bpl [int]=33554432**
maximum bytes per line. Increase if the pileup has many individuals.
- **-nLines [int]=50**
Number of lines to read at a time. Increasing this number will affect the RAM use.
- **-minQ [int]=0**
Minimum base quality score.

### Tutorial

Various softwares can generate pileup format but the most used one is samtools

```
samtools mpileup -b bam.filelist > sam.mpileup
```

if you can then use it as input to angsd
```
./angsd -pileup sam.mpileup -nInd 10 -fai hg19.fa.gz.fai -domaf 1 -domajorminor 1 -gl 1
```

# BCF/VCF files
BCF and VCF files (uncompressed, bgzipped `.vcf.gz` or `.bcf`) can be used as input. Choose the option that matches the FORMAT field with the genotype likelihoods or probabilities in your file:

- **-vcf-gl [filename]** use FORMAT/GL (log10 genotype likelihoods, `Type=Float`)
- **-vcf-pl [filename]** use FORMAT/PL (phred scaled genotype likelihoods, `Type=Integer`). They are converted to GL.
- **-vcf-gp [filename]** use FORMAT/GP (genotype probabilities, `Type=Float`)

Notes:
- The number of individuals and the chromosomes are taken from the header, so `-nInd` and `-fai` are not needed. The header must have `##contig` lines; if they are missing add them, e.g. with `bcftools reheader --fai ref.fa.fai`.
- Only biallelic SNPs are used. Indels, MNPs and other alleles that are not a single base are skipped, also when the file has no INFO/INDEL tag.
- A PL field declared as `Type=Float` gives "BAD SITE" warnings, PL must be `Type=Integer` as in the VCF specification.
- The FORMAT tag of the option must be in the header (e.g. `##FORMAT=<ID=PL,...>` for `-vcf-pl`), otherwise angsd stops with an error.
- With `-ref` or `-anc`, a `##contig` length that differs from the fasta gives a warning (BAM input stops with an error), and a `##contig` line without a length is not checked. Sites after the end of the fasta get N.
- `-r` and `-rf` can be used with an indexed file: `.bcf` needs a `.csi` index (`bcftools index`), `.vcf.gz` a `.tbi` or `.csi` index (`tabix -p vcf`).

<details>
<summary>./angsd -vcf-gl</summary>

```
----------------
multiReader.cpp:
	-nLines	50	(Number of lines to read)
	-beagle	(null)	(Beagle Filename (can be .gz))
	-bgen	(null)	(Bgen Filename)
	-vcf-GL	(null)	(vcf Filename (can be bcf compressed or uncompressed))
	-vcf-PL	(null)	(vcf Filename (can be bcf compressed or uncompressed))
	-vcf-GP	(null)	(vcf Filename (can be bcf compressed or uncompressed))
	-glf	(null)	(glf Filename (can be .gz))
	-glf3	(null)	(glf3 Filename (can be .gz))
	-glf10_text	(null)	(text glf Filename (can be .gz))
	-pileup	(null)	(pileup Filename (can be .gz))
	-intName 1	(Assume First column is chr_position)
	-isSim	0	(Simulated data assumes ancestral is A)
	-nInd	0		(Number of individuals)
	-minQ	13	(minimum base quality; only used in pileupreader)
	-fai	(null)	(fai file)
```
</details>


### Example

```
angsd -vcf-pl input.bcf -domajorminor 1 -domaf 1 -out out
```

### Arguments

- **-vcf-gl / -vcf-pl / -vcf-gp [filename]**
name of the vcf/bcf file, see above.

- **-nLines [int]=50**
Number of lines to read at a time. Increasing this number will affect the RAM use.

### Tutorial

Create a BCF file using your favorite software or using angsd
```
./angsd -b bam.filelist -dobcf 1 -gl 1 -dopost 1 -domajorminor 1 -domaf 1 -docounts 1 -snp_pval 1e-6
```

The BCF file from angsd has both GL and PL, so it can be used with either option
```
./angsd -vcf-pl angsdput.bcf -domaf 1 -domajorminor 1
```

# Genotype Likelihood Files

## -glf
A simple format for genotype likelihoods: This is the format used by *supersim* subprogram and the *-doglf 1* option in angsd.
This format is binary, 10doubles per individual. -nInd therefore needs to be supplied


<details>
<summary>../angsd/angsd -glf</summary>

```
	-> angsd version: 0.910-20-g553b991 (htslib: 1.2.1-192-ge7e2b3d) build(Dec  4 2015 12:17:14)
	-> Analysis helpbox/synopsis information:
	-> Command:
../angsd/angsd -pileup 	-> Fri Dec  4 12:17:53 2015
----------------
multiReader.cpp:
	-nLines	50	(Number of lines to read)
	-bpl	33554432 (bytesPerLine)
	-beagle	(null)	(Beagle Filename (can be .gz))
	-vcf-GL	(null)	(vcf Filename (can be .gz))
	-vcf-GP	(null)	(vcf Filename (can be .gz))
	-glf	(null)	(glf Filename (can be .gz))
	-pileup	(null)	(pileup Filename (can be .gz))
	-intName 1	(Assume First column is chr_position)
	-isSim	0	(Simulated data assumes ancestral is A)
	-nInd	0		(Number of individuals)
	-minQ	13	(minimum base quality; only used in pileupreader)
----------------
multiReader.cpp:
```
</details>


### Example


```
./angsd -glf data.glf.gz -nInd 10 -fai hg19.fa.gz.fai
```

### Arguments

- **-glf [filename]:**
name of the glf file (gunzipped).
Every genotype likelihood is saved as binary double log scaled. In the following order. AA,AC,AG,AT,... for each individual
- **-nInd [int]**
Number of individuals must be specified.
- **-fai [filename]**
The index to the reference genome.
- **-bpl [int]=33554432**
maximum bytes per line. Increase if the pileup has many individuals.
- **-nLines [int]=50**
Number of lines to read at a time. Increasing this number will affect the RAM use.
- **-minQ [int]=0**
Minimum base quality score.

### Tutorial

Simulate genotype likelihoods

```
supersim -outfiles data -nind 10 -nsites 100000 -errate 0.01 -depth 4
```

then use it as input to angsd

```
./angsd -glf data.glf.gz -nInd 10 -fai hg19.fa.gz.fai -domaf 1 -domajorminor 1
```


make GLF file from the chromosome 1

```
./angsd -GL 1 -out genolike -doGlf 1 -doMajorMinor 1  -doMaf 2 -SNP_pval 1e-6 -bam bam.filelist -r 1:
```

recalculate the allele frequencies

```
./angsd -glf genolike.glf.gz -nInd 10 -fai hg19.fa.gz.fai -domaf 2 -domajorminor 1
```

## -glf10_text
-glf10_text was added in commit: https://github.com/ANGSD/angsd/commit/46fc3edc181e80c4ad5e6bd644a64d23a5012e0e nov2 2017.
This allows for reading files in the output format as -doglf 4.
This is a simple text file with column 1 and column 2 being chromosome/scaffold and position. Then for each individual there are 10 logscaled genotype likelihoods in the order: AA,AC,AG,AT,CC,CG,CT,GG,GT,TT.
Example runs are:
First generate an example of this format:
```
./angsd -gl 1 -doglf 4 -bam list -out first -domajorminor 1 -domaf 1
```

This generates the file first.glf.gz. Which we can then use as input.
Example here:
```
 ./angsd -glf10_text first.glf.gz -nind 33 -domaf 1 -domajorminor 1 -fai fai.fai
```
Notice that -nInd and -fai needs to be supplied.

# Genotype Probability Files
## Beagle format
Genotype probabilities in gz beagle format can be used as input. The format used is the haplotype imputation format outputted from beagle http://faculty.washington.edu/browning/beagle/beagle.html. A newer version of beagle uses VCF files.

- **-beagle** reads the three values per individual as genotype probabilities.
- **-beagle-GL** reads them as genotype likelihoods, e.g. a beagle file made with `-doGlf 2`. The major and minor are taken from the file, so `-doMajorMinor` and `-GL` are not used, and the likelihood based analyses can be used: `-doMaf 1`, `-doPost`, `-doGeno`, `-doHWE` and `-doSaf 1`. The two alleles must be different bases (A, C, G, T or 0-3).

Both need `-fai`.


<details>
<summary>./angsd -beagle</summary>

```
	-> angsd version: 0.910-20-g553b991 (htslib: 1.2.1-192-ge7e2b3d) build(Dec  4 2015 12:17:14)
	-> Analysis helpbox/synopsis information:
	-> Command:
./angsd -beagle 	-> Fri Dec  4 14:03:22 2015
----------------
multiReader.cpp:
	-nLines	50	(Number of lines to read)
	-bpl	33554432 (bytesPerLine)
	-beagle	(null)	(Beagle Filename (can be .gz))
	-vcf-GL	(null)	(vcf Filename (can be .gz))
	-vcf-GP	(null)	(vcf Filename (can be .gz))
	-glf	(null)	(glf Filename (can be .gz))
	-pileup	(null)	(pileup Filename (can be .gz))
	-intName 1	(Assume First column is chr_position)
	-isSim	0	(Simulated data assumes ancestral is A)
	-nInd	0		(Number of individuals)
	-minQ	13	(minimum base quality; only used in pileupreader)
----------------
multiReader.cpp:
```
</details>

### Example

Example of estimating allele frequencies from beagle files

```
./angsd -out out -doMaf 4 -beagle file.beagle.gprobs.gz -fai ref.fai
```

Example of using the genotype likelihoods in a beagle file from -doGlf 2
```
./angsd -out out -doMaf 1 -doPost 1 -doGeno 2 -beagle-GL genolike.beagle.gz -fai ref.fai
```


### Arguments

- **-beagle [fileName]**
beagle file name. The file must be gzipped.
The file format is a single line per site. The first 3 coloums are
- markerName
- alleleA
- alleleB

For each individual 3 columns are added. These three columns should sum to one.


<details>
<summary>file with two individuals</summary>

```
marker alleleA alleleB NA06984 NA06984 NA06984 NA06986 NA06986 NA06986
chr9_95759065 G A 0.6563 0.3078 0.0358 0.5357 0.4016 0.0627
chr9_95759152 C A 1 0 0 0 1 0
chr9_95762332 G A 0.925 0.0734 0.0015 0.894 0.1031 0.0029
chr9_95762333 A T 0.8903 0.1067 0.003 0.811 0.1797 0.0093
chr9_95762343 G T 0.9149 0.0835 0.0017 0.8396 0.1541 0.0064
```
</details>

- **-intName [int]=1**
default 1. If the SNP name are written as chr_position this information will be parsed. If the SNP name is in another format then use -intName 0.
- **-fai [filename]**
The index to the reference genome

<details>
<summary>can also be obtained from the bam header</summary>

```
samtools view -H  file.bam | grep SN |cut -f2,3 | sed 's/SN\://g' |  sed 's/LN\://g' > ref.fai
```
</details>

- **-bpl [int]=33554432**
maximum bytes per line. Increase if the pileup has many individuals
- **-nLines [int]=50**
Number of lines to read at a time. Increasing this number will affect the RAM use
