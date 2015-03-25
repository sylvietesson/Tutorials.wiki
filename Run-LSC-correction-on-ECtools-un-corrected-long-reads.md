LSC and ECtools are two correction tools used to corrected long reads (LR) with short reads / unitigs (SR).
See tutorial LSC and ECtools correction and subsequent Celera Assembly.

### Step 1: identify and extract ECtools un-corrected LR reads
1: identify the identifiers of the reads corrected by ECtools in LR.fasta

        ./getUncorrected.pl ../LR.fasta > identifiers.txt

link to ./getUncorrected.pl (TOMAS)

2: create a database from LR.fasta

         makeblastdb -in LR.fasta -dbtype nucl -out LR -parse_seqids

3: discard corrected LR reads and maintain only the uncorrected ones

         blastdbcmd -db LR -entry_batch identifiers.txt -out uncorrECtools.fa

4: discard the text generated in front of each header e.g. >lcl| using for instance vim
         :%s/>lcl|/>/g

### Step 2: transform a FASTA file in FASTQ file

         fasta_to_fastq uncorrECtools.fa > uncorrECtools.fq

### Step 3: use the FASTQ file as an input file for LSC correction
see tutorial LSC correction and subsequent Celera Assembly [link](https://github.com/sylvietesson/Tutorials/wiki/LSC-correction-and-subsequent-Celera-Assembly)