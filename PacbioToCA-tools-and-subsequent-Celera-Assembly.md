pacBioToCA tools is a correction technique that use short reads (SR) from Illumina library to correct long reads (LR) from for instance pacbio.

pacBioToCA package comprise fastqToCA, pacBiotoCA and runCA program that are installed on dna.lundberg.gu.se server.

input files:

LR.fastq, SR_library_forward.fastq, SR_library_reverse.fastq

scripts:

pacbio.spec (configuration file for error correction), asm.spec ([link](https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/pacBioToCA) to configuration file for assembly)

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