LSC is a correction technique using short reads (SR) from Illumina library to correct long reads (LR, e.g. pacbio).

LSC package is installed on dna.lundberg.gu.se server.

location:
/usr/local/LSC_1_alpha/

input files:
LR.fastq and SR.fastq

scripts:
run.cfg (copy file from LSC package located on /usr/local/LSC_1_alpha to your working directory)
asm.spec that is a configuration file to run assembly ([copy asm.spec from link](https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/pacBioToCA) to )

programs: 
python, runLSC.py (/usr/local/LSC_1_alpha/bin/), bwa or bowtie, runCA

### Step 1: modify the configuration file
Change on your copied run.cfg the following entries:
- LR_pathfilename (LR.fastq) and SR_pathfilename (SR.fastq)
- LR_filetype and SR_filetype to fq
- number of threads 
- name of the output (output_foldername) and temp (temp_foldername) directories 
- choose an aligner and modify the parameters for the correction: for e.g.
clean_up = 0 (0: keep intermediary files, 1: keep useful intermediate files, 2: delete all)
bowtie2_options = --end-to-end -k 8 -f -L 15 --mp 1,1 --np 1 --rdg 0,1 --rfg 0,1 --score-min L,0,-0.08 --no-unal

check LSC manual for more information [link](http://www.healthcare.uiowa.edu/labs/au/LSC/)
check bowtie2 manual for alignment settings [link](http://bowtie-bio.sourceforge.net/bowtie2/manual.shtml)

### Step 2: run the correction analysis
        runLSC.py run.cfg

Note: Three files will be generated in the output_foldername:
- full_LR.fa 		= LR sequence with sections non-corrected and corrected by SR
- corrected_LR.fa 	= section of LR corrected by SR
- uncorrected_LR.fa	= section of LR corrected by SR before the correction occurs

Attention: for disk space reasons compress the generated output and temp folders, or use the clean_up options

### Step 3: Celera Assembly
To assemble your corrected reads you need to:
- convert FASTQ file to fragment FRG file 

        fastqToCA -libraryname library_name -technology pacbio-corrected -type sanger -reads corrected_LR.fq > corrected_LR.frg

- download the open source asm.spec. Check the options available for asm.spec looking at runCA -h
- run the correction

        runCA -d directory_name -p prefix_name -s asm.spec corrected_LR.frg > output_name.out

Note: The output file is a .qc located in folder_name/9-terminator/prefix_name.qc

