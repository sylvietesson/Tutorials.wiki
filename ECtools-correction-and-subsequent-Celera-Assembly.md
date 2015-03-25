ECtools is a correction technique using short reads or unitigs (SR) from Illumina library to correct long reads (LR) from for instance pacbio.

ECtools package is installed on dna.lundberg.gu.se and albiorix.bioenv.gu.se servers.

location of the package:
- on DNA server:         /usr/local/ectools-0.1
- on ALBIORIX server:    /state/partition1/home/local/bin/ectools/ 


input files: 	
LR.fasta and SR.fasta

scripts: 	
correct_EC.sh and asm.spec ([link tutorial](https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/pacBioToCA))

programs:
python, ectool package including partition.py, fasta_to_fastq, runCA

### Step1: split LR.fasta into several smaller files 
Example for each LR.fasta generate folder (000x) of 500 files (p0xxx) containing 20 LR sequences each
- on DNA server:

        python /usr/local/ectools-0.1/partition.py 20 500 LR.fasta

- on ALBIORIX server:

        python /state/partition1/home/local/bin/ectools/partition.py 20 500 LR.fasta

### Step 2:correct LR using SR
The script correct_EC.sh is used (link).
It calls for python scripts: pb_correct.py and pre_delta_filter.py. 
Several options are available: for e.g. size of the smallest alignment allowed, Minimum read length to output after splitting/trimming and Number of bases without a match after which nucmer breaks the alignment.

Note: 
- change the path to the unitigs SR.fasta
- change the path to python (e.g. on Albiorix: /usr/local/opt/python/bin/python)

Attention: 
If the run is not performed correctly you will received error message in your home and the following files will be created: correct_EC.sh.o*. Delete them before restarting the analysis.
- on DNA server: change x by the number of folder created in step1

        for i in {0001..000x}; do cd $i; qsub -q queue_name -cwd -j y -t 1:500 ../correct_EC.sh; cd ..; done
- on ALBIORIX server: change x by the number of folder created in step1

        for i in {0001..000x}; do cd $i; qsub -q queue_name -cwd -j y -t 1:500 ../correct_EC.sh; cd ..; done


And more text, followed by a ling to Simons [code.](https://github.com/StenbergSimon/CNV_pipe/blob/master/cnv_caller.py) 