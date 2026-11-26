Small program to do window statistics.

Here is what the program is supposed to do.

```
1) define a positionstart pS, as from the first position(on the genome) with data.
2) find a positionstep pE, which is pS+winsize. If pE is after the last position(on the genome) with data exit.
3) calculate statistics using the region that is spanned by pS and pE.
4) increment pS with stepsize, goto step 2).
```

For a description of the type. See the information regarding the fst window analysis here:

http://www.popgen.dk/angsd/index.php/Fst#Relative_window_positions.3F
```
./thetaStat
	'./thetaStat': a program to do neutrality test statistics using thetas.idx output from angsd

	do_stat	thetas and neutrality test statistics in windows or per chromosome
	print	print the thetas per site
	cat	merge thetas files with different chromosomes

	Examples:
	1) ./thetaStat print angsdput.thetas.idx
	2) ./thetaStat do_stat angsdput.thetas.idx -win 5000 -step 1000
	3) ./thetaStat cat chr1.thetas.idx chr2.thetas.idx -outnames merged

	Type './thetaStat do_stat', './thetaStat print' or './thetaStat cat' for more information
```
```
./thetaStat print

	./thetaStat print angsdput.thetas.idx [-r chrName]

	Prints the thetas per site to stdout: chromosome, position and the log of the
	Watterson, pairwise, singleton, H and L thetas

	-r chrName	Only print this chromosome

	Examples:
	1)./thetaStat print angsdput.thetas.idx
	2)./thetaStat print angsdput.thetas.idx -r chr2
```
```
./thetaStat do_stat

	./thetaStat do_stat .thetas.idx [-win INT -step INT -type [0,1,2] -r chrName -nChr INT -outnames outputprefix]

	Sums the thetas in windows and calculates Tajima's D, Fu & Li's F and D, Fay's H and Zeng's E.
	Writes one line per window to outputprefix.pestPG

	-win INT	Window size in bases. Without -win and -step there is one window per chromosome
	-step INT	Step size in bases
	-type INT	Where the first window starts (default 0)
			0: the first multiple of -step after the first position with data
			1: the first position with data
			2: position 1
	-r chrName	Only use this chromosome
	-nChr INT	Number of chromosomes in the sample (2 x individuals for diploids).
			Default is the number stored in the thetas file
	-outnames STR	Output prefix, default is the input filename (angsdput.thetas.idx.pestPG)

	Examples:
	1)./thetaStat do_stat angsdput.thetas.idx
	2)./thetaStat do_stat angsdput.thetas.idx -win 5000 -step 1000
	3)./thetaStat do_stat angsdput.thetas.idx -win 5000 -step 1000 -r chr1
	4)./thetaStat do_stat angsdput.thetas.idx -win 5000 -step 1000 -r chr1 -nChr 20 -outnames newoutputname
```

# Merging thetas files
If angsd and `realSFS saf2theta` were run per chromosome, the thetas files can be merged with `thetaStat cat`, like `realSFS cat` merges saf files. The data is copied as it is and a new index is written. The files must have different chromosomes and the same nChr.
```
./thetaStat cat

	./thetaStat cat file1.thetas.idx file2.thetas.idx [...] -outnames outputprefix
	./thetaStat cat -b file.list -outnames outputprefix

	Merges .thetas.idx/.thetas.gz files from 'realSFS saf2theta' into one, in the order given.
	Writes outputprefix.thetas.idx and outputprefix.thetas.gz

	A chromosome can only be in one of the files, and the files must be made from the same
	number of sampled chromosomes (nChr, 2 x individuals for diploids)

	-b file.list	A file with one .thetas.idx filename per line
	-outnames STR	Output prefix
```
Example
```
./thetaStat cat chr1.thetas.idx chr2.thetas.idx chr3.thetas.idx -outnames all
./thetaStat do_stat all.thetas.idx -win 50000 -step 10000 -outnames all.win
```

thetaStat exits with 1 on errors (unknown subcommand, missing option value, files that can't be read or merged).
