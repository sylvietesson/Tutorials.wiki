pacBioToCA tools is a correction technique that use short reads (SR) from Illumina library to correct long reads (LR) from for instance pacbio.

pacBioToCA package comprise fastqToCA, pacBiotoCA and runCA program that are installed on dna.lundberg.gu.se server.

input files:

LR.fastq, SR_library_forward.fastq, SR_library_reverse.fastq

scripts:

pacbio.spec (configuration file for error correction), asm.spec (configuration file for assembly)
[link](https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/pacBioToCA)

programs:

fastqToCA, pacBioToCA, runCA

### Step 1: Estimate the insert size and the standard deviation of SR libraries after trimming 
For instance you can generate a preqc report and calculate the mean and standard deviation out of it
- check the phred of the SR libraries (look at .fastq files) and if needed transform phred 64 in 33 

        sga preprocess --phred64 --pe-mode 1 SR_Forward.fastq SR_Reverse.fastq > SR_Pair_preprocess.fastq

- generate .bwt and .sai files

        sga index -a ropebwt --no-reverse -t number_threads SR_Pair_preprocess.fastq

- create a .preqc file
        sga preqc -t number_threads SR_Pair_preprocess.fastq > SR_Pair_preprocess.preqc

Note: if the coverage model fail to converge use:
        sga preqc -t numer_threads --force-EM SR_Pair_preprocess.fastq > SR_Pair_preprocess.preqc

- create a image and pdf report

        sga-preqc-report.py -o preqc_report --png SR_Pair_preprocess.preqc

- calculate the mean and standard deviation of the insert length

        cat SR_Pair_preprocess.preqc |perl -e '$start = 0; while (<>) {  if (/FragmentSize/) { $start = 1 }  elsif (/Kmer/) { exit } if ($start) { print; }   }' > t
        grep "[1-90]" t | tr -d ' '| tr -d ',' > t.num
        grep "[1-90]" t | tr -d ' '| tr -d ','| sort -k1 -n > t.num.sort
        perl calc_ave_and_std.pl t.num.sort

### Step 2: convert fastq file into fragment file
        fastqToCA -libraryname library_name -technology illumina -insertsize length standard_deviation -type sanger -innie -mates SR_library_forward.fastq,SR_library_reverse.fastq > SR.frg

### Step 3: correct LR using SR library
        pacBioToCA -length minimum_length_LR -partitions number_partitions_for_consensus -l library_name -t number_threads -s pacbio.spec -fastq LR.fastq SR.frg > run.out 
For e.g. -length 500 -partitions 200 (default)

Note: write all error messages in the run.out, add 2>&1 after run.out 

To improve the correction efficiency each LR and SR libraries need to be treated independently and run in parallel.
- write a script where you concatenate the output result for .fasta and .qual

        cat temp_folder*/corrected.fasta > LR_corrected.fasta
        cat temp_folder*/corrected.qual > LR_corrected.qual

- generate a fastq file
        trimFastqByQVWindow LR_corrected.fasta LR_corrected.qual trimmedQV.fasta trimmedQV.qual quality_thresold > trimmedQV.fastq
e.g. quality threshold: 29.5

### Step 4: convert fastq in fragment file
        fastqToCA -libraryname library_name -technology pacbio-corrected -type sanger -reads LR_corrected.fastq > LR_corrected.frg
or 
        fastqToCA -libraryname library_name -technology pacbio-corrected -type sanger -reads trimmedQV.fastq > trimmedQV.frg

### Step 5: run Celera Assembler
        runCA -p prefix_name -d folder_name -s asm.spec LR_corrected.frg > output_name.out
The output file is a .qc located in folder_name/9-terminator/prefix_name.qc

Note: Assembly can be perform on a subset dataset selected for a certain coverage and a certain length 
(link script Simon Stenberg). After estimation of the coverage desired, calculate the minimum length of the contig having this coverage.
- create a gatekeeper store

        gatekeeper -T -F -o asm.gkpStore trimmedQV.frg
- select a subset of the dataset

        gatekeeper -dumpfrg -longestlength library n_base-pair-length asm.gkpStore > cov.frg
- run the assembly 

        runCA -p prefix_name -d directory_name -s asm.spec cov.frg > output_name.out