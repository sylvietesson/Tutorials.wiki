pacBioToCA is a correction tool that use short reads (SR) from Illumina libraries to correct long reads (LR, e.g. pacbio).

pacBioToCA package comprise fastqToCA, pacBiotoCA and runCA programs that are installed on dna.lundberg.gu.se server.

input files:

LR.fastq, SR_library_forward.fastq, SR_library_reverse.fastq

scripts:

pacbio.spec that is a configuration file for error correction [link](https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/pacBioToCA)

asm.spec that is a configuration file for assembly [link](https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/pacBioToCA)

programs:

python, sga, fastqToCA, pacBioToCA, runCA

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

### Step 2: convert FASTQ file into fragment (FRG) file
        fastqToCA -libraryname library_name -technology illumina -insertsize length standard_deviation -type sanger -innie -mates SR_library_forward.fastq,SR_library_reverse.fastq > SR.frg

### Step 3: correct LR using SR libraries
        pacBioToCA -length minimum_length_LR -partitions number_partitions_for_consensus -l library_name -t number_threads -s pacbio.spec -fastq LR.fastq SR.frg > run.out 
For e.g. -length 500 -partitions 200 (default)

Note: to write all error messages in the run.out, add 2>&1 after run.out 

Observations: To improve the correction efficiency each LR and SR libraries need to be treated independently and run in parallel.
- concatenate the .fasta and .qual files

        cat temp_folder*/corrected.fasta > LR_corrected.fasta
        cat temp_folder*/corrected.qual > LR_corrected.qual

- generate a fastq file

        trimFastqByQVWindow LR_corrected.fasta LR_corrected.qual trimmedQV.fasta trimmedQV.qual quality_thresold > trimmedQV.fastq


### Step 4: convert FASTQ in fragment (FRG) file
        fastqToCA -libraryname library_name -technology pacbio-corrected -type sanger -reads LR_corrected.fastq > LR_corrected.frg
or

        fastqToCA -libraryname library_name -technology pacbio-corrected -type sanger -reads trimmedQV.fastq > trimmedQV.frg

### Step 5: run Celera Assembler
        runCA -p prefix_name -d folder_name -s asm.spec LR_corrected.frg > output_name.out
The output file is a .qc located in folder_name/9-terminator/prefix_name.qc

Note: Assembly can be performed on a subset dataset selected for a certain coverage and a certain length 
([link](http://wgs-assembler.sourceforge.net/wiki/index.php/PBcR#Assembly_of_Corrected_Sequences)).