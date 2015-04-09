ECtools is a correction technique using for instance unitigs from short read Illumina libraries to correct long reads (LR, e.g. pacbio).

ECtools package is installed on dna.lundberg.gu.se and albiorix.bioenv.gu.se servers.

location of the package: PATH_to_ectools
- on DNA server:         /usr/local/ectools-0.1
- on ALBIORIX server:    /state/partition1/home/local/bin/ectools/ 


input files: 	
LR.fasta and unitigs.fasta

scripts: 	
correct.sh (copy to your working directory from /usr/local/ectools-0.1) and asm.spec that is a configuration file to run assembly ([copy asm.spec section from link](https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/pacBioToCA))

programs:
python, nucmer package, ectool package including partition.py, fasta_to_fastq, runCA 

### Step1: split LR.fasta into several smaller files 
Example for each LR.fasta generate folder (000x) of 500 files (p0xxx) containing 20 LR sequences each
on server:

        python /PATH_to_ectools/partition.py 20 500 LR.fasta


### Step 2: correct LR using unitigs
Use the script correct.sh that should be located in your working directory.
It calls for python scripts: pb_correct.py and pre_delta_filter.py. 
Several options are available: for e.g. size of the smallest alignment allowed, minimum read length to output after splitting/trimming and number of bases without a match after which nucmer breaks the alignment.
For more information: [link](https://github.com/jgurtowski/ectools/blob/master/README)

Note: 
change the path in your copied correct.sh to unitigs.fasta and python (e.g. on Albiorix: /usr/local/opt/python/bin/python)

- on server: change x to the number of folders (000x) created in step1

        for i in {0001..000x}; do cd $i; qsub -q queue_name -cwd -j y -t 1:500 ../correct.sh; cd ..; done

Attention: 
If the run is not performed correctly you will receive error messages in your home directory and the following files will be created: correct.sh.o*. Delete them before restarting the analysis.

### Step3: concatenate corrected files
One corrected file (xx.cor.fa) is generated for each 500 files in each folder (000x)

        cat ????/*.cor.fa > corrected_xx.fa

Note: if you use several LR.fasta concatenate each corrected_xx.fa

        cat corrected_*.fa > corrected_all.fa

Attention: for disk space reasons compress your folders

### Step 4: Celera Assembly
To assemble your corrected reads you need to:
- convert your fasta file in fastq file and then in fragment file (file.frg)

        fasta_to_fastq corrected_all.fa > corrected_all_fa.fastq

        fastqToCA -libraryname library_name -technology pacbio-corrected -type sanger -reads corrected_all_fa.fastq > corrected_all_fa_fq.frg

- download the open source asm.spec. Check the options available for asm.spec looking at runCA -h
- run the correction

        runCA -p prefix_name -d folder_name -s asm.spec corrected_all_fa_fq.frg > output_name.out

Note: 
The output file is a .qc file located in the generated folder_name/9-terminator/prefix_name.qc