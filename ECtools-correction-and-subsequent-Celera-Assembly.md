ECtools is a correction technique using short reads or unitigs (SR) from Illumina library to correct long reads (LR) from for instance pacbio.

ECtools package is installed on dna.lundberg.gu.se and albiorix.bioenv.gu.se servers.

location of the package:
- on DNA server:         /usr/local/ectools-0.1
- on ALBIORIX server:    /state/partition1/home/local/bin/ectools/ 


input files: 	
LR.fasta and SR.fasta

scripts: 	
correct_EC.sh (link THOMAS) and asm.spec ([link to configuration file to run assembly](https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/pacBioToCA))

programs:
python, ectool package including partition.py, fasta_to_fastq, runCA

### Step1: split LR.fasta into several smaller files 
Example for each LR.fasta generate folder (000x) of 500 files (p0xxx) containing 20 LR sequences each
- on DNA server:

        python /usr/local/ectools-0.1/partition.py 20 500 LR.fasta

- on ALBIORIX server:

        python /state/partition1/home/local/bin/ectools/partition.py 20 500 LR.fasta

### Step 2: correct LR using SR
The script correct_EC.sh is used (link). It should be located in your working directory.
It calls for python scripts: pb_correct.py and pre_delta_filter.py. 
Several options are available: for e.g. size of the smallest alignment allowed, Minimum read length to output after splitting/trimming and Number of bases without a match after which nucmer breaks the alignment.

Note: 
change the path to the unitigs SR.fasta and to python (e.g. on Albiorix: /usr/local/opt/python/bin/python)

- on DNA server: change x to the number of folders (000x) created in step1

        for i in {0001..000x}; do cd $i; qsub -q queue_name -cwd -j y -t 1:500 ../correct_EC.sh; cd ..; done
- on ALBIORIX server: change x to the number of folder (000x) created in step1

        for i in {0001..000x}; do cd $i; qsub -q queue_name -cwd -j y -t 1:500 ../correct_EC.sh; cd ..; done

Attention: 
If the run is not performed correctly you will received error message in your home and the following files will be created: correct_EC.sh.o*. Delete them before restarting the analysis.

### Step3: concatenate corrected files
One corrected file (xx.cor.fa) is generated for each 500 files in each folder (000x)

        cat ????/*.cor.fa > correctedEC_xx.fa

Note: if you use several LR.fasta concatenate also the correctedfasta_xx.fa

        cat correctedEC_*.fa > correctedEC_all.fa

Attention: for disk space reasons compress your folders

### Step 4: Celera Assembly
To assemble your corrected reads you need:
- to convert your fasta file in fastq file and then in fragment file (file.frg)

        fasta_to_fastq correctedEC_all.fa > correctedEC_all_fa.fastq

        fastqToCA -libraryname library_name -technology pacbio-corrected -type sanger -reads correctedEC_all_fa.fastq > correctedEC_all_fa_fq.frg

- to download the open source asm.spec. To check the options available for asm.spec also look at runCA -h
- to run the correction

        runCA -p prefix_name -d folder_name -s asm.spec correctedEC_all_fa_fq.frg > output_name.out

Note: 
The output file is a .qc file located in the generated folder_name/9-terminator/prefix_name.qc
