# FastQC
To check the quality of all original files that was given, FastQC was used. This was run with the bash script 01_reads_quality_fastqc.sh. Three commands was used in the script to do FastQC for the trimmed DNA files, the trimmed RNA files and the raw RNA files. 

After this, I manually checked some of the output html files for the different types of sequence files. To make it more efficient I decided to run MultiQC as well, because to manually go through all output files from FastQC would take very long.

# MultiQC
MultiQC was run with the bash script 02_reads_quality_multiqc.sh. Here I also had three different commands for the three different types of sequence files. 

I looked through the output from MultiQC manually. All files looked OK. Therefore, I made the assumption that the already trimmed files were good enough as they were, they did not need any more trimming. The raw RNA files however, needed trimming anyway since they were not trimmed on beforehand. 

# Trimmomatic
To trim the raw RNA files, I used Trimmomatic. This was made to remove e.g. adapters from the reads that are still there from the sequencing. I used the option illuminaclip, which is said to remove adapters and other illumina specific sequences from the reads. 

# FastQC
After trimming the raw files, I ran FastQC on them to check the quality again. For one of the four sequences that I trimmed I did not get an html file from the FastQC (this was for the 2U file). This was beacuse the file was empty after trimming it. The trimming step might have removed the whole sequence since this unpaired sequence had so bad quality. When looking at the quality for the other three files, the quality looked good. Therefore I made the assumption that the trimming was ok for the files. 