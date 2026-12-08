# Latests
Odd versions are github versions...

## Github version (after 0.944)
https://github.com/ANGSD/angsd/compare/0.944...master

New options and output
- With `-P` above 1 the BAM/CRAM files are decompressed by a thread pool shared by all files. On 99 bam files `-doCounts 1 -P 4` went from 13.3s to 8.7s. It uses about 0.6MB more memory per file.
- `-r/-rf` regions that overlap give a warning, the sites in the overlap are used more than once, see [Regionfile](Regionfile).

Changed behaviour
- `-doGlf 5` has been removed, use `-doGlf 1` (binary) or `-doGlf 4` (text) for the 10 genotype likelihoods.
- `-doRad` is deprecated, use `-doCounts 1 -dumpCounts 4` or `-doSnpStat 1`.
- `-GL 4` stops with an error when a sample has a depth of 20000 or more at a site, see [Genotype Likelihoods](Genotype-Likelihoods).
- `-doMajorMinor 7` needs `-ref`, see [Major Minor](Major-Minor).
- Missing or wrong arguments for `-doGeno`, `-doPost`, `-doMaf`, `-doMajorMinor`, `-GL`, `-doGlf`, `-iCounts` and `-doRad` exit with code 1 instead of 0.

Bug fixes
- A BAM/CRAM file without reads (empty, all reads filtered or none in a `-r/-rf` region) could stop the other files, so most of their data was lost or sites were printed twice.
- `-doGeno` called individuals without data as major/major with `-postCutoff` below 1/3.
- `-iCounts 2` skipped sites without indels.
- `-show 1` crashed or gave a wrong pileup for reads with an indel before the first aligned base (e.g. 5S2D10M).
- Crashes: `-doMajorMinor 6/7` with N bases, `-doMajorMinor 1/4/5` when no major/minor could be chosen, an unknown `-doMajorMinor`, `-doMajorMinor 7` without `-ref`, and `-doRad` with more than one sample or input other than BAM/pileup.

realSFS
- New: a population can be given as several saf files, as a comma separated list or a text file with one .saf.idx per line, e.g. one per chromosome, so `realSFS cat` is not needed, see [realSFS](RealSFS#several-saf-files-per-population).
- New: `realSFS cat` joins the parts of a chromosome from several saf files (e.g. angsd run on parts of a chromosome with `-r`), and checks all files before merging.
- Faster: the saf files are decompressed with the `-P` threads (loading chr1 with 40 samples, `-P 16`: 1m37s to 54s; `realSFS cat` of 25 saf files: 8m22s to 1m37s), and `fst index` and `saf2theta` compress their output with them.
- Faster EM: the SFS index is computed with strides, and only the SFS values a site touches are normalized. Same results.
- Changed result: with `-fold 1` and 2 or more populations, only the middle bin of the anti-diagonal had weight 2, so the folded 2d/3d SFS (and the fst from it) had too little mass there. Unfolded and 1d SFS are unchanged.
- Bug fixes: `-nSites` stopped after the first chromosome when a block ended at the end of a chromosome; `-resample_chr` added an empty chromosome when there were fewer sites than expected; `-m 0` crashed for a large SFS; ctrl+c wrote an SFS from part of the sites. Now ctrl+c writes the SFS of the last whole EM iteration and exits with 1.
- Bug fixes: `fst stats2` counted one site too many per window and handled the windows at the start and end of a region or chromosome wrongly; `fst print` had no Fst column name for 2 populations; `dadi` read outside the fasta at chromosome ends and handled fixed sites wrongly; `text2saf -isbanded 0` dropped the last value of each site.
- Errors exit with code 1 instead of 0 or a crash: truncated or wrong files (e.g. a .saf.gz instead of a .saf.idx), bad saf bands, bad `-r` regions, unknown options and options without a value, and runs without sites.
- The help texts are complete: `-P` (default 4, the help said `-cores 1`), `-sfs`, `-sites`, `-whichFst`, `-v`, and usage for `fst index/stats/stats2/print`, `saf2theta`, `dadi` and `winsfs`.

## 0.944 (2026-11-26)
https://github.com/ANGSD/angsd/compare/0.943...0.944

New options and output
- `-beagle-GL` reads a beagle file (e.g. from `-doGlf 2`) as genotype likelihoods, see [Input](Input#beagle-format).
- `thetaStat cat` merges thetas files from different chromosomes, see [thetaStat](ThetaStat).
- realSFS writes the weighted fst of a 2d sfs to stderr, see [Fst](Fst).
- `-doBcf` writes FORMAT/AD with `-doCounts`, and missing GL/PL/GP for samples without data, see [Vcf](Vcf).
- angsd prints how many reads were read, used and removed by each read filter, see [Input](Input#read-counts). The .arg file is written at the start of the run.

Changed behaviour
- realSFS `-seed` is 0 by default, so the seed is taken from the clock and `-bootstrap` gives new replicates in every run. `-seed -1` gives the old behaviour, see [realSFS](RealSFS).
- `-doError` also uses the sites after the last block of `-minSites` sites, see [Error estimation](Error-estimation).
- `-doSaf 3` has been removed. `-doSaf` with `-beagle` input needs `-doSaf 4`.
- BAM/CRAM files that are not sorted by position, are damaged, or have no index with `-r/-rf` stop with an error.
- The snpStat filters (`-sb_pval`, `-hwe_pval`, ...) need `-doSnpStat 1`, and `-hetbias_pval` needs `-doGeno`, see [SnpFilters](SnpFilters).
- A vcf/bcf `##contig` length that differs from the fasta is a warning, not an error.
- `-sites` files must have 2, 3, 4 or 7 columns, see [Sites](Sites).
- Errors now exit with code 1 instead of 0 in angsd, realSFS and thetaStat.

Bug fixes
- `-doSaf` with `-nThreads` above 1 and vcf/beagle/glf input could put the last sites of a chromosome in the index of the next one.
- `-doSaf` wrote the saf values of other sites when a filter after it (e.g. `-sb_pval`) removed sites.
- realSFS with `-sites` used other chromosomes when a chromosome had no sites.
- `-rmTriallelic` left out the AA genotype and removed biallelic sites.
- `-pileup` input read `,` as a forward strand base, so `-sb_pval` removed most sites.
- Large PL values in vcf/bcf input gave -inf likelihoods.
- `-doAsso` gives a nan p-value instead of stopping when a phenotype has no variance.
- `-doError` with `-nThreads`, `-doCounts` (`-dumpCounts 5`, `-minQfile` with the depth filters, `-doEBD`), `-doSnpStat` (crashes with long reads and MAPQ 255), `-doAbbababa` (unsorted regions, `-seed`), `-doAncError` (.ancErrorChr) and `-sites` indexing.

## Earlier versions
- 0.942 https://github.com/ANGSD/angsd/compare/0.942...0.943
- 0.941 https://github.com/ANGSD/angsd/compare/0.941...0.942
- 0.940 https://github.com/ANGSD/angsd/compare/0.940...0.941
- 0.939 https://github.com/ANGSD/angsd/compare/0.939...0.940
- 0.937 https://github.com/ANGSD/angsd/compare/0.937...0.939
- 0.935 https://github.com/ANGSD/angsd/compare/0.935...0.937
- 0.933 https://github.com/ANGSD/angsd/compare/0.933...0.935
- 0.931 https://github.com/ANGSD/angsd/compare/0.931...0.933
- 0.929 https://github.com/ANGSD/angsd/compare/0.929...0.931
- 0.927 https://github.com/ANGSD/angsd/compare/0.925...0.927
- 0.925 https://github.com/ANGSD/angsd/compare/0.923...0.925
- 0.923 https://github.com/ANGSD/angsd/compare/0.921...0.923
- 0.921 https://github.com/ANGSD/angsd/compare/0.918...0.921
- 0.918 https://github.com/ANGSD/angsd/compare/0.916...0.918
- 0.916 https://github.com/ANGSD/angsd/compare/0.914...0.916
- 0.914 https://github.com/ANGSD/angsd/compare/0.912...0.914
- 0.912 https://github.com/ANGSD/angsd/compare/0.911...0.912
- 0.911 https://github.com/ANGSD/angsd/compare/0.910...0.911
- 0.910 https://github.com/ANGSD/angsd/compare/0.901...0.910
- 0.901 https://github.com/ANGSD/angsd/compare/0.900...0.901
- 0.900 https://github.com/ANGSD/angsd/compare/0.800...0.900
- 0.800 https://github.com/ANGSD/angsd/compare/0.700...0.800
- 0.700 https://github.com/ANGSD/angsd/compare/0.615...0.70

# 0.6***
- 0.614 https://github.com/ANGSD/angsd/compare/0.614...0.615
- 0.613 https://github.com/ANGSD/angsd/compare/0.613...0.614
- 0.613 https://github.com/ANGSD/angsd/compare/0.612a...0.613
- 0.612 https://github.com/ANGSD/angsd/compare/0.610...0.612a
- 0.610 https://github.com/ANGSD/angsd/compare/0.609...0.610a
- 0.609 https://github.com/ANGSD/angsd/compare/0.608...0.609
- 0.608 not super usefull but we now compile with knetfile, so users can use remote .fa files. I really recommend that users download the fasta instead.
- 0.607 changed name of all abstract base classes to the more reasonable abc*.cpp. Included contamination and the iCounts format. Added a templated class so users can see how to access the internal datastructures.
- 0.606 added more info in the thetaStat subprogram renamed all analysis classes to abc*.cpp.
- 0.605 continued updating the Eunjung code
- 0.604 added a 'job' array for the analysis classes which should greatly reduce the number of needed function call. I doubt that will make any noticeable speed difference. Has copied and modified some code from Eunjung (from jnovembre lab) for a banded approach in the saf calculation. This is not working yet -doSaf 2
- 0.603 1) fixed wrong branching if users used simfiles. 2) fixed 2 bugs in the inbreeeded angsd_realSFS.cpp. Very small changes
- 0.602 1) programs output the actual chromosome, if there is a mismatch between the fasta and bamheader 2) added a check that the index files (fa vs fai,bam vs bai) is newer than the index. 3) Program now validates that the .so and include files used are the same.
- 0.601 1) started the move to includeflags/discardflags, outcommented in this version 2) validates that data has been generted for the different samples by looking at difference between values, instead of comparing againts -0.0. 3) MAF estimates now skips estimation for a site if the updated GL shows that GLs are noninformative.
- 0.600 fixed a change in default FLAGS when using bam files. If you hadn't removed the unmapped reads from your bamfiles these would have been included in the analysis.

# 0.589 to 599
- 0.589 removed soap/sim/glf/glfclean(bin and text) and tglf.
- 0.590 added text mpileup as new input format. Very useful
- 0.591 refactored the file reading, moved the arguments to multi reader, such that all file reading is done from multi reader. FREEZE version. We will only allow bug fixes in the next many versions.
- 0.592 -pest output in angsd_realSFS.cpp. smartcounts. fixed a bug in hetplas. edited the printout msg for 'if you really want angsd to exit' -pest output in angsd_realSFS.cpp. smartcounts. fixed a bug in hetplas. edited the printout msg for 'if you really want angsd to exit'. Maybe fixed an unknown bug. line 2 in .arg or screen output is now commandline used, and some other visual stuff. Program didn't complain if -doMaf but no -domajorminor. if chromosomesome name contained ':" it wouldn't work strchr->strrchr
- 0.593 fixed a strange bug, where the program would crash if, no analysis was chosen. fixed the 'shouldbeone' bug.
- 0.594 nochanges
- 0.595 nochanges
- 0.596 fixed a bug in persite depth counter (double count of C alleles). fixed a bug in smartcount subprogram.
- 0.597 treemix input file generation from smart counts
- 0.598 fixed a wrong compile flag in one of the utility programs 'smartCount'
- 0.599 many much more informative information if users forgot to add -fai argument. Fixed a bug in parsing of arguments with -doSaf 4.

# <0.570 and <0.588
- 0.571 removed bf's from maf classs, negative values of -domaf disabled dumping of files, inbreeding has been added
- 0.572 Some funky new approach for the makefile is now being used, minor bug fixes (minDepth -> setMinDepth, extra header column in thetas.gz has been fixed)
- 0.573 added better info barfiles have different header. Added check if length of supplied reference/ancestral doesn't match bamheader. autosize in emOptim2 for 2dsfs. Fixed subtle issue if very large coverage between bamfiles, now the 'biggests(file size)' is used to select region instead of the first baffle. Netaccess is now deprecated.
- 0.574 modifed emOptim2 so now compiles on mac
- 0.575 smaller fixes to the inbreeding parsing, added p-value in analysisMaf instead of the raw llh.
- .0.576 -doSNP and -minLRT now deprecated, please use -SNP_pval instead
- 0.577 bugfix for -SNP_pval if value was one 1. doHWE now called -HWE_pval and can be used for filtering.
- 0.578 speedup in hew stuff
- 0.579 fixed an extremely rare assertion error (program was working, assertion was off). Redid all strcmp to strcasecom. Fixed a bug in -doMaf 2 with -snp_pval
- 0.580 nochanges...
- 0.581 if trimming has been enabled, N's will be plugged in instead of the bases. A number of small changes.
- 0.582 nochanges...
- 0.583 1) changed bugfix when using counts based estimator for major/minor 2) keepsites is now using the effecive number of samples in all cases 3) changed output of maf to a 'nicer' format
- 0.584 updated internal testing scripts.
- 0.585 1) fixed 'baq complains even though -ref was supplied' 2) fixed -doMajorMinor 4 and doMajorMinor 5 (sites not discarded) 3) added trumendounsly better information for the -sites 4) added some check for -doPost 5) program can now exit uncleanly if ctrl+c is pressed 3 times. 6) added an else to catch wrong arg in theteStat.
- 0.586 1) fixed parsing of pars if input is -sim1 2) fixed a bug in -doFasta 3 (the ebd one) 3) fixed a printout problem in -doFasta
- 0.587 1) fixed a number of minor instances where memory wasn't being freed/delete (mostly for keeping valgring silent) 2) fixed a memleak if -sites files contained 4 columns but -doMajorMinor not 3. 3) fixed a memory leak that could occur if -doPost 2 and -doMaf 0.
- 0.588 1) fixed small printout error that could cause segfaults in rare cases. 2) change stderr to pos+1 3) changed some checks of user supplied pars 4) fixed a stack overflow if a very long -rf file was supplied.

# old
## Dirty
- 0.16 Is now bundled with SAMtools-0.1.17 and the mpileup (and friends) command be used for passing data to dirty.
- 0.17 added extra options -minInd and -minMaf, for only printing and using sites above a threshold
- 0.18 added option to pass reference and ancestral allele as fasta files.(using faidx format) (doMaf is now encoded internally as a MAF_(UN)KNOWN_TYPE)
- 0.19 added support for tglf inputfiles, -tglf -posfile see runexamples, also added the likeratio test for snp calling
- 0.20 Added the check for missing data, before the major/minor. included -realSFS, changed the deallocation of the -doMAF results, such that its proper cleaned up.
- 0.21 refactored pml.cpp into pml_estError_genLikes.cpp and pml_freq_asso.cpp (fixed a bug that preventede -samglf and samglfclean from working)
- 0.22 Well this update was a mixture of edits from user:albrecht and BGI so its difficult to give a concise description
- .0.23 Program can now read simulated files (single pop only) An example can be seen in "full example ... sfs" and input types.
- 0.24 added the tajima estimator. This should go in tandem with some R scripts. Had to modify parseargs, shared, and pml_freq_asso
- 0.25 the depth is now being populated when using mpileup -g. The program can now get the counts from mpileup
## ANGSD
# <0.5
- 0.01.a - 0.01.b The bfgs now supports threading, maybe anders implemented a heteorzygosity estimator.
- 0.01.c A problem if we didn't observe any llh, caused the MAF estimator to 'nan'.
- 0.02 Fixed small bug in bfgs optimization of sfs optimization. When choosing a region bigger than what was covered by the .sfs file the program would hang. Added genotypecaller, added -sfsEst to the realSFS part of the program.
- 0.03 added and documented genotypecaller, can dump counts,-realSFS 1 dumps positions, -realSFS 2 is deprecated,S,pi and tajima has been added to sfstools along with possibility to do prior
- 0.3 clean version with less features. The lost features will be reintroduced later.
- 0.43 first very clean version, everything should be included
- 0.441 rewrote the SOAPsnp GL model, -L and -maxQ is not needed anymore. Also added an option to choose an output dir for the recalibration matrix
- 0.4471 error estimation is now working, the fasta reading is now threadsafe. all GLs are now likeratios.
- 0.512 After 0.500 we have changed the internal structure such that each chunk is enforced to be on the same chr. version c) fixes a problem of hardclipping
- 0.515 Alot of legacy code has been removed from mUppile.cpp. Program can now use remote files, build on code from SAMtools
- 0.520 Alot more legacy code has been removed from mUpPile.cpp. Program now does baq and adjustment of mapQ similar to -C in samtools. Also compiles on osx, but this is not supported
- 0.535 Bug in internal representation of mapQ's (only problematic for mapQ>128), we now use the flag to determine if a read has mapped. calcstat is now deprecated, users should use the bgid program now.
- 0.538 changed position output in association part. Fixed incorrect assert assumption in mUpPile.cpp. Added some downsampling options for errorEst and changed internal buffering when reading beagle files to allow for >10k individuals.
- 0.549 to many changes to remember


# <0.5 and <0.570
- 0.551 tajima paper is now published, so the emOptim2 and bgid has now been properly documented. plink output is now supported and some snp filters can be outputted.
- 0.552 minor bug when calling genotypes without defining postcutoff -> missingness couldnt occur. removed the optimSFS and emOptim from the default compilelist
- 0.553 uint removed from code.
- 0.554 plugged in sfstools functionality into main angsd, (ability to output log posts)
- 0.555 anders added some concensus stuff
- 0.556 updated the filtering (if binary rep of keep file is incomplete it is removed again. It checks timestamps to see if file has been updated), folded spectra analysis should now be working
- 0.557 There was a bug in the realsfs part of the code, that was created in the 0.556 version. 0.557 is simply a fix of this, and the removal of a warning compiler flag in the msToGlf subprogram. We only observed the problematic compiler flag on a osx machine
- 0.558 tempversion,from this version bgid is now called thetaStat
- 0.559 abbababa
- 0.560 analysisCount.cpp has been updated to the nice standard of the wiki
- 0.561 program now compiles on clang, many small compiler warnings has been fixed.
- 0.562 Merge of forked versions, abba-baba fasta.
- 0.563 minQ filter has been moved to a much earlier step. Previously it was downstream classes that checked this. Now a base will be set to 'n' if it is below the threshold
- 0.564 cleaned up funky pars maf/asso such that all results are in ->extras[]
- 0.565 moved file reading stuff from shared to analysisFunction in namespace ail::
- 0.566 cleaned up small things, added a newer version of hetplas
- 0.567 cleaned up small things again. Started to add single pars e.g. -P -b
- 0.568 refactored compile order in general.cpp
- 0.569 added saf genotype calling, changed name from -realsfs to -doSaf
- 0.570 modified emOptim2 to estimate nSites and tell how much memory it will use, fixed empty -bam file
