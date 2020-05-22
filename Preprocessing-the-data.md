## FastQC
FastQC is a tool to check the quality of the reads creating during sequencing. The results one gets from FastQC can be used to see if the reads are good enough to continue with further analyses, or if the reads need to be trimmed due to different artifacts they might have from the sequencing. 

Most of the reads we got was already trimmed for the start. Because of this, my expectations were that those would probably be of high quality already. However, there were four RNA reads that were raw (not trimmed), that I expected to be of less quality. 

FastQC was run for all reads using a batch script, [01_reads_quality_fastqc.sh](https://github.com/JenniferJ95/Genome_Analysis/blob/master/codes/01_reads_quality_fastqc.sh). Three commands were used in the script to do FastQC for the trimmed DNA reads, the trimmed RNA reads and the raw RNA reads. 

Then some of the html created by FastQC was manually checked for the different types of reads. Since there was a lot of files to go through, this would have been very time consuming to do for all the files. A more efficient way was therefore to run MultiQC as well. 

## MultiQC
MultiQC was run with the bash script 02_reads_quality_multiqc.sh. Here I also had three different commands for the three different types of sequence files. 

I looked through the output from MultiQC manually. All files looked OK. Therefore, I made the assumption that the already trimmed files were good enough as they were, they did not need any more trimming. The raw RNA files however, needed trimming anyway since they were not trimmed on beforehand. 

## Trimmomatic
To trim the raw RNA files, I used Trimmomatic. This was made to remove e.g. adapters from the reads that are still there from the sequencing. I used the option illuminaclip, which is said to remove adapters and other illumina specific sequences from the reads. 

## FastQC
After trimming the raw files, I ran FastQC on them to check the quality again. For one of the four sequences that I trimmed I did not get an html file from the FastQC (this was for the 2U file). This was beacuse the file was empty after trimming it. The trimming step might have removed the whole sequence since this unpaired sequence had so bad quality. When looking at the quality for the other three files, the quality looked good. Therefore I made the assumption that the trimming was ok for the files. 