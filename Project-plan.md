# Aim
The purpose of this project is to re-analyze a part of the data and the genome analyzed in the original article. Also, to re-evaluate the biological conclusions. Questions I would like to answer during the project are the following. Are the transcriptomes or the genes different for the hindlimbs and the forelimbs? Is the transcriptome different for the forelimbs and hindlimbs for the three different stages, and in which way do they differ? 

# Analyses
Steps for the analyses, more explanation is found below the list. The times given here is the estimated times for how long it takes to run each software for the data that will be used during the project. 
1. Preprocessing the reads 
* Quality check with FastQC, ~ 3 min
* Trimming with Trimmomatic, ~ up to 10 min per file
* Quality check with FastQC, ~ 3 min
2.	Genome assembly with SOAPdenovo, ~ 1,5 h
3.	Assembly quality assessment with MUMmerplot, ~ 5 min
4.	Maybe do genome assembly again, with Spades, ~ up to 7 days
5.	Assembly quality assessment with MUMmerplot, ~ 5 min
6.	Transcriptome assembly with Trinity, ~ 1,5 h
7.	Assembly quality assessment with MUMmerplot, ~ 5 min
8.	Structural annotation with Maker2, first round ~ 3,5 h, following rounds ~ up to 60 min
9.	Functional annotation with eggNOGmapper, ~ 1 h (online)
10.	Mapping/alignment with Tophat, ~ up to 30 min per file
11.	Differential expression analyses with HTSeq, ~ 5 min
12.	Extra analyses (if there is time left)

The first step is to preprocess the reads. A quality check for the reads is the first thing I will do, using FastQC. Depending on the result from this, some reads might need to be trimmed in order to remove parts with low quality or adapters that are still present on the reads. This I expect will be necessary especially for the raw RNA sequences we have. The trimming will be done using Trimmomatic. After the trimming, the reads that were trimmed will again go through a quality check to ensure a good quality. 

Then a genome assembly (for DNA) will be performed using SOAPdenovo. After this I will to an assembly evaluation using MUMmerplot to see if the assembly was good enough. If the assembly was not good enough, a new assembly will be done but this time using Spades. Then a new assembly evaluation will be made, again using MUMmerplot. The assembly with Spades can take up to seven days, which is very long. So, this will be considered in the time frame for different checkpoints for the project. 

Transcriptome assembly (for RNA) is the next step, which will be performed using Trinity. For this assembly, a quality assessment is again done using MUMmerplot. 

After this, annotation will be done to predict what genetic elements I have in the assemblies. A structural annotation will be made, using Maker2. And a functional annotation will be made, using eggNOGmapper. 

A mapping/alignment to a reference is the next step to prepare for the differential expression analysis. For this I will use Tophat which is used for RNA-Seq reads. Then HTSeq will be used to count how many reads that map on genomic features/genes. This to look at the expression of different genes and do the differential expression analysis. 

If I have more time in the end, I will do some of the extra analyses too. But right now I don’t know which ones I will do, this will be decided later if I have time to do some of them. 

# Time frame
My deadline for the project in total is set by me to de 24th of May, since everything will be checked on the 25th. 

### The following time frames were given in the student manual:
* 17/4: genome assembly (week 17)
* 28/4: transcriptome assembly (week 18)
* 5/5: annotation (week 19)
* 8/5: RNA mapping (week 19)

For the deadline 17/4, my plan is to have checked of all my points so that I at least have run the genome assembly with SOAPdenovo by then. And if needed, started the genome assembly with Spades, but since this can take up to 7 days to run, I may not have time to do it so that it is finished by this deadline. 

### More detailed time frame with what I aim to do week by week

### Week 14
1. Preprocessing the reads
* Quality check with FastQC
* Trimming with Trimmomatic
* Quality check with FastQC

### Week 15
No work due do exam week.

### Week 16 
2. Genome assembly with SOAPdenovo

### Week 17
3. Assembly quality assessment with MUMmerplot
4. Maybe do genome assembly again, with Spades
5. Assembly quality assessment with MUMmerplot

### Week 18
6. Transcriptome assembly with Trinity
7. Assembly quality assessment with MUMmerplot

### Week 19
8. Structural annotation with Maker2
9. Functional annotation with eggNOGmapper
10. Mapping/alignment with Tophat

### Week 20
11. Differential expression analyses with HTSeq

### Week 20-21
Analyze of the results and prepare presentation. 
If there is time left, do extra analyses. 

# Data
During the project, both DNA- and RNA sequencing data will be handled as well as all the outputs from the different softwares that will be used. I think these things will take up most of the total space needed to store everything for the project. The scripts and other things needed to complete the project will probably not take up that much space. 

# Organizing data
I plan on organizing my working directory in a similar way as the example in the student manual, page 7, since I think that is a clear and good structure presented there.  
