### 30/3
Making of the project plan and starting to look into how UPPMAX works. 

### 3/4
I created folders to organize all files in the project. Then made links to the original data so I can use it during the project. Then FastQC was ran on all sequence files, both DNA and RNA. I manually looked how the result was from FastQC. MultiQC was made for all of the files. Then I look at the result again. This to get a better overview of the result of all files.

### 10/4
I ran Trimmomatric to get rid of adapters in the raw RNA sequence files. Then did FastQC for the sequences that were trimmed.

### 15/4
Ran SOAPdenovo on the DNA sequences. 

### 17/4
Ran nucmer on the output from SOAPdenovo to be able to then run MUMmerplot.
Ran MUMmerplot.

### 23/4
Ran MUMmerplot again to get a png file as output. The plot did not look good. Therefore, I made a script to remove short contigs (sequence_cleaner.py). Used the script to remove all contigs shorter than 1000bp. 

Then after removing the short contigs, I ran nucmer and then mummerplot again. Here the result looked good. No need to do DNA assembly with spades.

### 28/4
Started the process of doing transcriptome assembly (RNA assembly). Trinity was going to be used for this. I chose to use genome guided transcriptome assembly. Therefore, I had to first run bowtie2 to get indexes. Then I ran Tophat to align the transcriptome to the genome. 

### 29/4
Ran Trinity for transcriptome assembly with the output I got from Tophat. 

### 5-15/5
Been trying to run maker2 to do the structural annotation but it did never work.

### 16/5
Ran samtools to look at the content of the bam file from tophat, the file accepted_hits.bam. Then run HTseq on this file together with the original annotation from the paper. 

### 18/5
Ran eggnogmapper for functional annotation. 

Ran TopHat again, this time with each sample one by one, in total TopHat was run 18 times for the 18 different files. Then ran Samtools on the ouputs to get only the pair-ends in a file from each output and also to get single-ends in one file. After this run HTSeq again, this time with only the pair-ends. 

### 19/5
Had to rerun TopHat and HTSeq again because I thought the last approach was wrong. 

Then started with the differential expression and DESeq in R.

### 20/5
Continued to work on the analysis with DESeq and finished that part of the project.

### 21/5
Worked on putting the "wrong" results and codes used during the project into specific folders to sort them out from the codes and results that was the correct ones. Also started to organize all the last parts I wanted on the wiki.

### 22/5 
Writing on the wiki and analyzing results from the project. 

### 23/5
Writing on the wiki and analyzing results from the project. 

### 24/5
Writing on the wiki and analyzing results from the project. 

### 25/5
Writing on the wiki and analyzing results from the project. 
Make the powerpoint for the presentation of the project.