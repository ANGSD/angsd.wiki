angsd can write the sites it analyses to a BCF file. The old `-doVcf 1` option (vcf.gz output) has been removed; use `-doBcf 1` instead.

Supply
- **-doBcf 1**

This writes what the other options calculate, so it needs `-doMajorMinor`, and it uses
- `-gl` for the GL and PL tags
- `-doPost` for the GP tag
- `-doGeno` for the GT tag
- `-doMaf` for the AF tag
- `-doCounts` for the DP and AD tags. AD is the depth of each allele per sample, in the order of the alleles in the record (major,minor, or REF and the ALT alleles with `-doMcall`)

when they are given.

A sample without data at a site (no reads in its BAM, or missing GL in vcf/bcf input) has missing GL, PL and GP (`.`), like GT. Older versions wrote `0,0,0` and `0.333,0.333,0.333`, which looks like data. The DPR tag, which was declared in the header but never written, has been removed.

There is one sample per input file. By default the sample names are the file names as given with `-b`. With `--ignore-RG 0` the SM tag of the @RG lines is used when a file has exactly one SM, otherwise the file name. Names that are used twice get `_2`, `_3` etc. added.


## Example
A full example commandline is given below:

```
./angsd -b list.list -dobcf 1 -gl 1 -dopost 1 -domajorminor 1 -domaf 1 -docounts 1 -snp_pval 1e-6
```

## Output files
This will generate a bcf file called angsdput.bcf. It can be viewed with `bcftools view angsdput.bcf`, and it can be used as input to angsd with `-vcf-gl`, `-vcf-pl` or `-vcf-gp`, see [Input](Input#bcfvcf-files).

<details>
<summary>bcftools view angsdput.bcf (some header lines and the first columns, from the test data in test/bamlikes)</summary>

```
##FORMAT=<ID=AD,Number=R,Type=Integer,Description="Allelic depths">
##FORMAT=<ID=PL,Number=G,Type=Integer,Description="List of Phred-scaled genotype likelihoods">
##FORMAT=<ID=DP,Number=1,Type=Integer,Description="Number of high-quality bases">
##FORMAT=<ID=GL,Number=G,Type=Float,Description="scaled Genotype Likelihoods (loglikeratios to the most likely (in log10))">
##FORMAT=<ID=GP,Number=G,Type=Float,Description="Genotype Probabilities">
#CHROM	POS	ID	REF	ALT	QUAL	FILTER	INFO	FORMAT	bamlikes/s1.sam	bamlikes/s2.sam
1	56	.	G	A	.	PASS	NS=2;DP=332;AF=0.250163	DP:AD:GL:PL:GP	322:168,150:-27.3856,0,-29.367:274,0,294:6.16741e-28,1,7.16522e-31	10:10,0:0,-3.01034,-12.3504:0,30,124:0.999349,0.000651125,4.96388e-14
```
</details>

QUAL is missing unless `-doMcall 1` is used.

## References
