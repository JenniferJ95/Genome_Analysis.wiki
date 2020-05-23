## FastQC
FastQC is a tool to check the quality of the reads creating during sequencing. The results one gets from FastQC can be used to see if the reads are good enough to continue with further analyses, or if the reads need to be trimmed due to different artifacts they might have from the sequencing. 

Most of the reads we got were already trimmed for the start. Because of this, I expected that those would probably be of high quality already. However, four RNA reads were raw (not trimmed), that I expected to be of less quality. 

FastQC was run for all reads using a batch script, [01_reads_quality_fastqc.sh](https://github.com/JenniferJ95/Genome_Analysis/blob/master/codes/01_reads_quality_fastqc.sh). Three commands were used in the script to do FastQC for the trimmed DNA reads, the trimmed RNA reads and the raw RNA reads. Then some of the HTML files created by FastQC were manually checked for the different types of reads. Since there were a lot of files to go through, this would have been very time consuming to do for all the files. A more efficient way was therefore to run MultiQC as well. 

## MultiQC
This is a method used to sum up all results, from e.g. FastQC and other bioinformatics analyses, across several samples into one report instead. This makes it much less time consuming to go through the results if there are many samples. 

MultiQC was run with the batch script [02_reads_quality_multiqc.sh](https://github.com/JenniferJ95/Genome_Analysis/blob/master/codes/02_reads_quality_multiqc.sh). Three commands for MultiQC was used to sum up the results from FastQC into three files. One for the trimmed DNA reads, one for the trimmed RNA reads, and one for the raw RNA reads. 

The output from MultiQC was checked manually. All the reads had good quality. Therefore, the assumption was made that the already trimmed reads were good enough as they were and didn't need any more trimming. The raw RNA reads however, needed trimming anyway since they had not been trimmed at all.

[[/codes/images_wiki/multiqc_trimmed_dna.png]]   

## Trimmomatic
To trim the raw RNA files, I used Trimmomatic. This was made to remove e.g. adapters from the reads that are still there from the sequencing. I used the option illuminaclip, which is said to remove adapters and other illumina specific sequences from the reads. 

## FastQC
After trimming the raw files, I ran FastQC on them to check the quality again. For one of the four sequences that I trimmed I did not get an html file from the FastQC (this was for the 2U file). This was beacuse the file was empty after trimming it. The trimming step might have removed the whole sequence since this unpaired sequence had so bad quality. When looking at the quality for the other three files, the quality looked good. Therefore I made the assumption that the trimming was ok for the files. 