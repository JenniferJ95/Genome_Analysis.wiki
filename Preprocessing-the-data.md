## FastQC
FastQC is a tool to check the quality of the reads creating during sequencing. The results one gets from FastQC can be used to see if the reads are good enough to continue with further analyses, or if the reads need to be trimmed due to different artifacts they might have from the sequencing. 

Most of the reads we got were already trimmed for the start. Because of this, I expected that those would probably be of high quality already. However, four RNA reads were raw (not trimmed), that I expected to be of less quality. 

FastQC was run for all reads using a batch script, [01_reads_quality_fastqc.sh](https://github.com/JenniferJ95/Genome_Analysis/blob/master/codes/01_reads_quality_fastqc.sh). Three commands were used in the script to do FastQC for the trimmed DNA reads, the trimmed RNA reads and the raw RNA reads. Then some of the HTML files created by FastQC were manually checked for the different types of reads. Since there were a lot of files to go through, this would have been very time consuming to do for all the files. A more efficient way was therefore to run MultiQC as well. 

## MultiQC
This is a method used to sum up all results, from e.g. FastQC and other bioinformatics analyses, across several samples into one report instead. This makes it much less time consuming to go through the results if there are many samples. 

MultiQC was run with the batch script [02_reads_quality_multiqc.sh](https://github.com/JenniferJ95/Genome_Analysis/blob/master/codes/02_reads_quality_multiqc.sh). Three commands for MultiQC was used to sum up the results from FastQC into three files. One for the trimmed DNA reads, one for the trimmed RNA reads, and one for the raw RNA reads. 

The output from MultiQC was checked manually, the mean quality scores for the different data sets can be seen in figure 1, 2 and 3. All the reads had good quality. Therefore, the assumption was made that the already trimmed reads were good enough as they were and didn't need any more trimming. The raw RNA reads however, needed trimming anyway since they had not been trimmed at all beforehand.

![Result from multiqc trimmed DNA reads](https://github.com/JenniferJ95/Genome_Analysis/blob/master/images_wiki/multiqc_trimmed_dna.png)
Figure 1: Result from MultiQC for the trimmed DNA reads. 

![Result from multiqc trimmed RNA reads](https://github.com/JenniferJ95/Genome_Analysis/blob/master/images_wiki/multiqc_trimmed_rna.png)
Figure 2: Result from MultiQC for the trimmed RNA reads.

![Result from multiqc raw RNA reads](https://github.com/JenniferJ95/Genome_Analysis/blob/master/images_wiki/multiqc_raw_rna.png)
Figure 3: Result from MultiQC for the raw RNA reads.

## Trimmomatic
Trimmomatic is used to trim and crop data from Illumina as well as removing adapters from these reads. Depending on the library preparation used during the sequencing, the adapters can cause problems in further analyses of the reads. 

In this project Trimmomatic was used to trim the four raw RNA reads. This was made using the following lines of codes directly in the command line at Uppmax:

`salloc -A g2020008 -p core -n 2 -t 00:59:00`

`module load bioinfo-tools`

`module load trimmomatic`

`java -jar $TRIMMOMATIC_HOME/trimmomatic.jar PE -trimlog rna_seq_trimLogFile /home/jennij/Genome_Analysis/data/rna_data/raw_data/sel2_SRR1719266.1.fastq.gz /home/jennij/Genome_Analysis/data/rna_data/raw_data/sel2_SRR1719266.2.fastq.gz sel2_SRR1719266.trimmed_1P.fastq.gz sel2_SRR1719266.trimmed_1U.fastq.gz sel2_SRR1719266.trimmed_2P.fastq.gz sel2_SRR1719266.trimmed_2U.fastq.gz ILLUMINACLIP:$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa:2:30:10 LEADING:17 TRAILING:17`

The important thing to do was to remove adapters and other sequencing artifacts from the reads, which was done using the option illuminaclip. A minimum quality of 17 was chosen for both ends for the reads because that was what was used in the article. 

## FastQC after Trimmomatic
After trimming the raw reads, the quality had to be checked again for those reads. To do this FastQC was run with the batch script [03_reads_quality_fastqc.sh](https://github.com/JenniferJ95/Genome_Analysis/blob/master/codes/03_reads_quality_fastqc.sh). For one of the four trimmed reads the HTML file was missing from the output from FastQC. The one missing was from the 2U file. The trimmed read was manually checked and it showed that it was empty after the trimming. This could have happened because the read had really low quality, which resulted in the trimming step removing the whole sequence, which can happen for unpaired reads sometimes. When looking at the quality for the other three files, the quality looked good. Therefore the assumption was made that the trimming step was ok for the files and there was no need to do further trimming on them. 