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
Been trying to run maker2 to do the structural annotation but it have not worked.

### 16/5
Starting the differential expression.
Ran samtools to look at the content of the bam file from tophat, the file accepted_hits.bam. Then run HTseq on this file together with the original annotation from the paper. 

###