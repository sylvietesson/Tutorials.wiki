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


And more text, followed by a ling to Simons [code.](https://github.com/StenbergSimon/CNV_pipe/blob/master/cnv_caller.py) 