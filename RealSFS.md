- This program will estimate the (multi) SFS based on a .saf file generated from the **./angsd [options] -doSaf **.

- It can also textoutput the saf files.

- It can also convert to the old format.

- You can also specify regions of analysis using -r chromoname:start-stop

- you can also estimate fst and pbs with realSFS see [Fst PCA](Fst-PCA).

- You can also supply -sites directly to the realSFS subprogram for choosing a subset of sites. This could be useful if you are interested in the spectra for different functional categories.

- You can run angsd on the separate chromosomes and give realSFS the list of saf files, or merge them into one saf file with `realSFS cat`, see [Several saf files per population](#several-saf-files-per-population).

See also [SFS Estimation](SFS-Estimation) and [2d SFS Estimation](2d-SFS-Estimation).
# Options
```
./realSFS
Usage:
	realSFS [options] deme1.saf.idx [deme2.saf.idx ...]	(calculates [multi-]SFS)
	realSFS subcommand					(displays usage for subcommands)
	A population can be given as several saf files, eg. one per chromosome, as a comma separated list
	(chr1.saf.idx,chr2.saf.idx) or a text file with one .saf.idx file per line. They are read as one
	saf file, every chromosome must be in only one of them (join the parts of a split chromosome with realSFS cat)
Options:
	-r chrom[:start-end]	(use only sites in specified region)
	-sites FILE		(use only these sites: 'chr pos' per line, index the file first with 'angsd sites index FILE')
	-P 4			(number of threads for the EM and for reading the saf files; -cores is the same)
	-tole 1e-10		(stop the EM when the log likelihood improves less than this)
	-maxiter 100		(maximum number of EM iterations)
	-sfs FILE		(start values for the EM: an SFS on one line, e.g. the output of an earlier run)
	-bootstrap 0		(number of bootstrap replicates)
	-resample_chr 0		(0 = bootstrap sites; 1 = bootstrap chromosomes/contigs)
	-emaccl 1		(0 = regular EM; 1 = accelerated EM; -m is the same)
	-fold 0			(0 = unfolded SFS; 1 = folded SFS)
	-nsites 0		(0 = use all sites; N = estimate an SFS for each block of N sites, one per line)
	-onlyonce 0		(1 = with -nsites, only the first block)
	-seed 0			(random seed for start values and bootstrap; 0 = from the clock; -1 = flat start values and a fixed seed)
	-whichFst 0		(the Fst written to stderr for 2 populations: 0 = Reynolds; 1 = Bhatia/Hudson)
	-v 0			(1 = also write the log likelihood and the SFS (as probabilities) of every EM iteration to stdout)
Subcommands:
	bins			(print SFS bins corresponding to flattened output)
	cat			(concatenate SAF files, e.g. one per chromosome, into one)
	check			(checks that positions are ordered correctly)
	dadi			(call SFS bin for each site via empirical Bayes)
	fst			(index and calculate per-site Fst)
	print			(print SAF in various formats)
	print_header		(print SAF index information)
	saf2theta		(create inputs for theta calculation in bands)
	text2saf		(convert text saffile to binary safv4 file)
	winsfs			(experimental: an SFS for each block of -nsites sites)
Examples:
	#one-dimensional SFS
	./realSFS deme.saf.idx

	#one-dimensional SFS for all of chromosome 22
	./realSFS deme.saf.idx -r chr22

	#two-dimensional SFS for all of chromosome 22
	./realSFS deme1.saf.idx deme2.saf.idx -r chr22

	#two-dimensional SFS from one saf file per chromosome, deme1.list has a .saf.idx file on each line
	./realSFS deme1.list deme2.list

	#estimate an SFS for each block of 500 million sites (a block can span several chromosomes)
	./realSFS deme.saf.idx -nsites 500000000

	#estimate the SFS for a specified region (e.g. around a gene)
	./realSFS deme.saf.idx -r chr2:135000000-140000000

	#generate 100 bootstrap replicates of SFS by resampling contigs
	./realSFS deme.saf.idx -bootstrap 100 -resample_chr 1
Notes:
	Output is the maximum likelihood estimate of sites for each SFS bin, as a flattened array. If multiple index files are supplied, the joint SFS is calculated. To see the SFS bins associated with each value in the array, use the 'bins' subcommand (especially useful for folded multidimensional SFS). With -bootstrap N the output is N bootstrap replicates, one per line, and not the MLE (run without -bootstrap for the MLE).
```
## Estimating SFS
```
#1d sfs
./realSFS afile.saf.idx [-sfs FNAME -P nThreads -tole tole -maxIter INT -nSites INT]
#2dsfs
./realSFS pop1.saf.idx pop2.saf.idx [-sfs FNAME -P nThreads -tole tole -maxIter INT -nSites INT]
#3dsfs
./realSFS pop1.saf.idx pop2.saf.idx pop3.saf.idx [-sfs FNAME -P nThreads -tole tole -maxIter INT -nSites INT]
```
The saf files are generated using [./angsd -doSaf](SFS-Estimation).
- **-sfs is a file containing the expected values of the SFS (an SFS on one line, e.g. the output of an earlier run) that is used as the start point for the EM optimisation.**
- **-tole When the difference in successive likelihood values in the EM algorithm gets below this value the optimisation will stop**
- **-P number of threads to allocate to program**
- **-nSites Estimate an SFS for each block of this many sites (one per line). If nothing is supplied the program will use the entire saf file**
- **-maxIter maximum number of iterations in the EM algorithm**

You can also specify a region to use for estimating the SFS
```
./realSFS pop1.saf.idx pop2.saf.idx -r chr22:10000000-20000000
```

## Several saf files per population
A population can be given as several saf files, e.g. one per chromosome from separate angsd runs, without merging them first:
```
#comma separated
./realSFS chr1.saf.idx,chr2.saf.idx,chr3.saf.idx
#or a text file with one .saf.idx file per line (lines starting with # are skipped)
ls pop1.chr*.saf.idx >pop1.list
ls pop2.chr*.saf.idx >pop2.list
./realSFS pop1.list pop2.list -P 8 >pop1.pop2.sfs
```
The files are read as one saf file, so the result is the same as for a saf file merged with `realSFS cat`. It works everywhere a .saf.idx file can be given (`fst index`, `saf2theta`, `print`, ...), except `print -oldout 1`.
- Every chromosome must be in only one of the files. A chromosome split over several saf files (e.g. angsd run with `-r` on parts of it) must be joined with `realSFS cat` first.
- The files must have the same number of samples (nChr) and the same saf version.

```
#single population
./realSFS print pop1.saf.idx
#two populations
./realSFS print pop1.saf.idx pop2.saf.idx
#two populations chr2 from 100mb to 110mb
./realSFS print pop1.saf.idx pop2.saf.idx -r chr2:100000000-110000000
```

And you can convert to the old <0.800 format using -oldout 1.

# Estimating 1d SFS
```
realSFS sfstest.saf.idx -P 4 >sfs.em
```


The **realSFS** program will read in a block of the genome (from the .saf) file, and for this region it will estimate the SFS.

The size of the block can be choosen using -nSites argument, otherwise it will try to read in the entire saf file.

If you have .saf file larger than -nSites (you can check the number of sites in the .saf.pos file), then the program will loop over the genome and output the results for each block.
So each line in the output is an SFS for a block of sites.

# Estimating 2dsfs
```
./realSFS pop1.saf.idx pop2.saf.idx [-sfs FNAME -P nThreads -tole tole -maxIter INT -nSites INT]
```

# Output
Main results are printed to the stdout. These are the expected values.
For 2dsfs the results is a single line, assuming we have n categories in population1 and m categories in population2, then the first m values will be the SFS for the first category in population1, etc.

For two populations realSFS also writes the weighted fst of the 2d sfs to stderr (Reynolds, or Bhatia/Hudson with `-whichFst 1`), e.g.
```
	-> Fst (weighted, Reynolds) from the 2d sfs: 0.042349
```
This is the same value as the weighted fst from `realSFS fst index` followed by `realSFS fst stats`, so for a global fst you don't need those two steps. stdout is still only the sfs. It is not given with `-fold 1`. See [Fst](Fst).

# Random seed and bootstrap
The EM starts from random start values, and `-bootstrap` resamples sites (or chromosomes with `-resample_chr 1`). Both use `-seed`:
- **-seed 0** (default): the seed is taken from the clock and written to stderr (`-> Using 1234 as seed, use -seed 1234 to get the same result again`). Every run gives new bootstrap replicates.
- **-seed N**: a fixed seed, so the run can be repeated.
- **-seed -1**: flat start values and a fixed seed. This was the default in 0.943 and earlier, and it gives the same bootstrap replicates in every run.

Because the start values are random, the estimated SFS can differ slightly between runs. Use a fixed seed (or `-seed -1`) to get exactly the same result.

# Using an sfs file with -sfs
The `-sfs` option (used by `saf2theta`, `fst index`, `dadi` and as start values) needs a file with a single sfs on one line. With `-nSites` (and `-bootstrap`) realSFS writes one sfs per line, and realSFS stops with an error if such a file is given with `-sfs`. Sum the lines into one sfs first, e.g.
```
awk '{for(i=1;i<=NF;i++)s[i]+=$i}END{for(i=1;i<=NF;i++)printf "%f ",s[i];print ""}' blocks.sfs >sum.sfs
```

# Exit codes
realSFS and its subcommands exit with 1 on errors, so pipelines stop: a saf, fst or `-sfs` file that can't be read or is truncated, a wrong file type (e.g. the .saf.gz instead of the .saf.idx), an unknown option or an option without a value, a bad `-r` region, or no sites to use.

# NB
Use as many sites as possible, for more reliable estimates.
# -nSites
The -nSites is used for choosing a max number of sites that should be used for the optimization. Using more sites will give you more reliable estimates. If you dont specify anything it will try to load all sites into memory.

# Using NGStools/NGSpopgen
The software from Matteo Fumagalli https://github.com/mfumagalli expects the old format saf files, and these can be generated using realSFS

```
#example using three pops
realSFS print pop1.saf.idx pop2.saf.idx pop3.saf.idx -oldout 1
#example using two pops
realSFS print pop1.saf.idx pop2.saf.idx -oldout 1
```

This will then generate a single **shared.pos.gz** file, and a **.saf** file for each saf file. The output will only be generated for the sites that exists in all populations.

# Merge SAF files
```
./realSFS cat
	-> This will cat together .saf files from angsd
	-> The saf files must have the same number of chromosomes (nChr) and the same saf version
	-> A chromosome can be split over several saf files if the positions don't overlap, the parts are joined
	 Examples:
		 'realSFS cat chr1.saf.idx chr2.saf.idx -outnames merged -P 10'
		 'realSFS cat -b file.list -outnames merged -P 10'
		 Possible options: -b file.list -P nThreads 
```
- All saf files are checked before anything is written. Different saf versions, a different nChr, or parts of a chromosome with overlapping positions give an error (exit code 1) and no output.
- The parts of a chromosome are joined in the order of their positions, so they can be given in any order.
- `-P` threads are used for both reading and writing.
- Merging is not needed for realSFS itself, see [Several saf files per population](#several-saf-files-per-population).
