This page describes the **-sites** filtering that angsd allows. This functionality allows the user to supply a list of sites for which the analysis will be limited to. If you are interested in regions you could consider to use the **-r/-rf** options, as described in [Filters](Filters). The **-sites** will read all input data (but limit the analyses to those defined by -sites), where as the **-r/-rf**, will use the indexing of BAM files. The **-sites** and **-r/-rf** can be used in combination.

You should therefore limit your analyses to the chromosomes/scaffolds for which you have sites you want to analyse (beeing the chromsomes in your -sites file).
This can be done with (assuming sites.txt is your -sites sites.txt file).

- **NB the positions are one indexed. Which means there should never be a position of zero.**
```
cut -f1 sites.txt |sort|uniq >chrs.txt
```
And append **-rf chrs.txt** to your argument list.

# Brief overview
```
abcFilter.cpp:
	-sites		(null)	File containing sites to keep. Columns can be:
				 (chr pos)
				 (chr regStart regStop)
				 (chr pos major minor)
				 (chr pos major minor af ac an)
	-minInd		0	Only use site if at least minInd of samples has data (requires BAM/CRAM or pileup input)
	-setMinDepthInd	1	Only count a sample as having data if it has at least this depth (same option as in -doCounts, 1 and -1 are the same here)
	-capDepth	-1	Only use the first capDepth reads of each sample at each site, in pileup order (requires BAM/CRAM or pileup input)
	-strict		1	(experimental) 0: -sites only removes chromosomes that are absent from the file
	1) You can force major/minor by -doMajorMinor 3
	And make sure file contains 4 columns (chr tab pos tab major tab minor)
```
```
./angsd sites
	Examples:
	1) ./angsd sites index filename.txt [-o offset -compl doCompl]
	2) ./angsd sites print filename.txt [chromosome]
	3) ./angsd sites print_header filename.txt [chromosome]
```
The -sites file is a nice ascii text file. ANGSD requires that a binary index version is generated. This is done by
```
angsd sites index your.file
```

# Details
- **-sites filename**
File containing the sites to include in analysis. If the site does not exist in the sequencing data, then the sites will of course not be included in the output.
- **-minInd [int]**
Only keep those sites where we have data for at least this number of individuals.


We support these kinds of inputfiles for filtering. The number of columns must be the same on every line.

1. 2 columns: chromosome and position
1. 3 columns: regions like chr tab regStart tab regStop. The positions are 1-based and both regStart and regStop are included (this is not BED, see below). regStop must not be before regStart.
1. 4 columns: chromosome, position, major and minor
1. 7 columns (experimental): chromosome, position, major, minor, af, ac and an

Other numbers of columns give an error. Errors when indexing, e.g. a chromosome that appears in two separate parts of the file, exit with code 1.

Only sites contained in the filter file will be outputted. If you supply an augmented filter for the purpose of forcing a major and minor state then remember to supply '-doMajorMinor 3'

A filter file is supplied to ANGSD with the command
```
-sites filename
```
And this file should be indexed before hand

```
angsd sites index filename
```
## Example of filter file for single sites
Example of a filter file.
```
chr1  100001
chr1  2500000
chr1  347348
```
## Example of filter file for regions
Example of a filter file.
```
chr1  100 220
chr1  1234 2234
chr1  1000000 2000000
```

## Example of augmented filterfile
Example of a file containing information of major and minor. File must be tab seperated.
```
1	728951	T	C
1	752721	A	G
1	754182	A	G
1	754334	T	C
1	760912	C	T
1	776546	G	A
1	779322	G	A
1	838555	A	C
```
The major and minor state can also be encoded as 0,1,2,3,4. With 0=A,1=C,2=G,3=T,4=N

We do not require the positions to be sorted, but we require that the file is grouped by chromosome name. A chromosome that appears twice (with another chromosome in between) gives an error.

## Internal representation
If a filter file has been supplied as '-sites filter.txt', then ANGSD will parse the entire filter.txt file and generate binary representations and dump these in the outputfiles called
1. filter.txt.bin
1. filter.txt.idx

These can be printed using the command
```
angsd sites print filter.txt
```
With 4 or 7 columns, `sites print` writes the major and minor as bases (A, C, G, T).

# Requirements
The file should be sorted according to column1.
This can be achieved by:
```
sort -k1 unsorted.txt >sorted.txt
```
# Bedfiles?
If you want to use bed files, you need to convert to the native angsd format.

Bedfiles are chr pos1 pos2 value, and are zero indexed. Furthermore pos1 is included, but pos2 is not included.
You can convert to angsd format with

```
awk '{print $1"\t"$2+1"\t"$3}' input.bed >angsd.file
```
