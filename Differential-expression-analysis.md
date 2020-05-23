The last step in this project was to perform a differential expression analysis. This is when one performs statistical analysis for a normalized read count to look for changes in expression levels between different samples or groups. 

## TopHat
For the differential expression analyses, each sample needed to be aligned one by one and therefore, TopHat was run again. This time using the batch script [15_tophat_different_samples.sh](https://github.com/JenniferJ95/Genome_Analysis/blob/master/codes/15_tophat_different_samples.sh). In this script, all 18 commands to run TopHat for the 18 different samples was gathered. To view the results in the _accepted_hits.bam_ files from TopHat, a batch script [13_samtools.sh](https://github.com/JenniferJ95/Genome_Analysis/blob/master/codes/13_samtools.sh) was used where Samtools was used to write the results into a new file. This file was then manually examined to see that the bam file from TopHat was ordered by position. This could be seen by the increasing numbers for the positions in column 4. 

## HTSeq
...

## DEseq
...