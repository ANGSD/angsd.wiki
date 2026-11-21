angsd can write the sites it analyses to a BCF file. The old `-doVcf 1` option (vcf.gz output) has been removed; use `-doBcf 1` instead.

Supply
- **-doBcf 1**

This writes what the other options calculate, so it needs `-doMajorMinor`, and it uses
- `-gl` for the GL and PL tags
- `-doPost` for the GP tag
- `-doGeno` for the GT tag
- `-doMaf` for the AF tag
- `-doCounts` for the DP tag

when they are given.

There is one sample per input file. By default the sample names are the file names as given with `-b`. With `--ignore-RG 0` the SM tag of the @RG lines is used when a file has exactly one SM, otherwise the file name. Names that are used twice get `_2`, `_3` etc. added.


## Example
A full example commandline is given below:

```
./angsd -b list.list -dobcf 1 -gl 1 -dopost 1 -domajorminor 1 -domaf 1 -docounts 1 -snp_pval 1e-6
```

## Output files
This will generate a bcf file called angsdput.bcf. It can be viewed with `bcftools view angsdput.bcf`, and it can be used as input to angsd with `-vcf-gl`, `-vcf-pl` or `-vcf-gp`, see [Input](Input#bcfvcf-files).

<details>
<summary>bcftools view angsdput.bcf (first columns)</summary>

```
##FORMAT=<ID=PL,Number=G,Type=Integer,Description="List of Phred-scaled genotype likelihoods">
##FORMAT=<ID=DP,Number=1,Type=Integer,Description="Number of high-quality bases">
##FORMAT=<ID=GL,Number=G,Type=Float,Description="scaled Genotype Likelihoods (loglikeratios to the most likely (in log10))">
##FORMAT=<ID=GP,Number=G,Type=Float,Description="Genotype Probabilities">
#CHROM	POS	ID	REF	ALT	QUAL	FILTER	INFO	FORMAT	smallNA06985.mapped.ILLUMINA.bwa.CEU.low_coverage.20111114.bam
1	14000202	.	G	A	.	PASS	NS=27;DP=72;AF=0.270106	DP:GL:PL:GP	3:-1.99745,0,-5.49693:20,0,55:0.0134085,0.986591,5.81364e-07
```
</details>

QUAL is missing unless `-doMcall 1` is used.

## References
