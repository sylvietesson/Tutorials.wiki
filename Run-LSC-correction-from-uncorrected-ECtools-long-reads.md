LSC and ECtools are two correction tools used that correct long reads (LR, e.g. pacbio) with either short reads (SR) or unitigs. See also tutorials LSC and ECtools correction and subsequent Celera Assembly.

### Step 1: identify and extract ECtools un-corrected LR reads
1: identify the identifiers of the reads corrected by ECtools in LR.fasta

        ./getUncorrected.pl ../LR.fasta > identifiers.txt

script from Tomas Larsson:

        #!/usr/bin/perl
        #Simple script to extract the identifiers of reads that were not corrected by ECtools
        use strict; 
        use warnings;
        use diagnostics;
        
        my$originalFasta = $ARGV[0];
        my$currentID = "";
        
        my@CorrectedReadIdentifiers = `grep ">" ./*/*.cor.fa`; #This is rather slow but it works... Make sure you get the path right.
        
        foreach my$line (@CorrectedReadIdentifiers) {
             $line =~ s/^.*>//;
             $line =~ s/_corrected.*$//;
             }
        
        open (INFILE, $originalFasta) || die "Can not open fasta" . 
        $originalFasta ."\n";
        
        while(my$line = <INFILE>) {
             chomp $line;
             if ($line =~ /^>/) {
                 $line =~ s/^>//;
                 if ( grep( /^$line$/, @CorrectedReadIdentifiers ) ) {
                    #print "Hit!", "\n"; Just for testing
                    #Don't do anything for the corrected ones
                 } else {
                     print $line, "\n"; #Print out the uncorrected ones
                  }
              }
        }
        
        close INFILE;
        
        exit;
        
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