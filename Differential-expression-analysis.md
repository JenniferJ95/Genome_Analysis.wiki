The last step in this project was to perform a differential expression analysis. This is when one performs statistical analysis for a normalized read count to look for changes in expression levels between different samples or groups. 

## TopHat
For the differential expression analyses, each sample needed to be aligned one by one and therefore, TopHat was run again. This time using the batch script [15_tophat_different_samples.sh](https://github.com/JenniferJ95/Genome_Analysis/blob/master/codes/15_tophat_different_samples.sh). In this script, all 18 commands to run TopHat for the 18 different samples was gathered. To view the results in the _accepted_hits.bam_ files from TopHat, a batch script [13_samtools.sh](https://github.com/JenniferJ95/Genome_Analysis/blob/master/codes/13_samtools.sh) was used where Samtools was used to write the results into a new file. This file was then manually examined to see that the bam file from TopHat was ordered by position, this because it is required for the next step which was HTSeq. That it was ordered could be seen by the increasing numbers for the positions in column 4. 

## HTSeq
HTSeq is a Python package that is used to count the number of reads for genes etc. in the genome. For the specific case of this project, HTSeq was used to count the number of times each gene-id appeared for the different samples.

The first step to do was to sort out the paired-end reads from the single-end reads from the _accepted_hits.bam_ files. This was made using Samtools and the batch script [17_samtools_paired_single.sh](https://github.com/JenniferJ95/Genome_Analysis/blob/master/codes/17_samtools_paired_single.sh). The script takes first all the paired-end reads and save them into a new file, then doing the same with the single-ended reads. This was necessary because HTSeq only works on paired-ended reads. 

HTSeq was then run for each one of the files containing the paired-ended reads alignment. This means that the batch script [18_htseq_diff_samples.sh](https://github.com/JenniferJ95/Genome_Analysis/blob/master/codes/18_htseq_diff_samples.sh) used 18 commands for HTSeq, one for each sample. The output from HTSeq was then analyzed using DESeq2 in R.

## DESeq2 in R
DESeq2 in R is one way to examine the results from HTSeq and find the genes that have different expression levels between different groups or samples. This is done by setting different conditions to do the comparisons between. 

In this part, the different expression levels were visualized in RStudio locally, not on Uppmax. The code for the analysis is found in the R script [deseq.R](https://github.com/JenniferJ95/Genome_Analysis/blob/master/codes/deseq.R). During this step I chose to do differential expression analysis between the forelimb and the hindlimb to see what genes differed between the tissues for the bats. Unfortunately I had not time to do analyses for the differen development stages as I in the beginning of the project wanted to do.

The analysis resulted in 20 interesting gene id's that showed different expression levels between the forelimb and the hindlimb. This result is presented in more detail in the [Results](https://github.com/JenniferJ95/Genome_Analysis/wiki/Results) section. 