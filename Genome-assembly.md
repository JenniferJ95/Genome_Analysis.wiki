## SOAPdenovo
SOAPdenovo is one of several tools that can be used to perform a de novo genome assembly. This one is suitable when you want to assembly short reads, like reads from Illumina as in this case. It can be used for large genome and has been proven good for genomes in human-size, which makes it suitable for this analysis since it handles a genome from a mammal. 

During the analysis, SOAPdenovo was run using the batch script [04_soapdenovo.sh](https://github.com/JenniferJ95/Genome_Analysis/blob/master/codes/04_soapdenovo.sh). In the command used, the flag -K was set to 49, which means that the kmer was specified to 49. This parameter was used because they used a kmer of 49 in the article. The result from the assembly was then validated using MUMmerplot. 

## NUCmer
NUCmer is a tool for alignment that uses mummer to find all possible unique matches from e.g. the contig file from a genome assembly. 

MUMmerplot cannot handle the output from SOAPdenovo exactly as they were since it does not accept the format of those files. To create a file that MUMmerplot could have as input NUCmer was used. To do this the following lines of code was run for the output file from SOAPdenovo for the contigs:

`salloc -A g2020008 -p core -n 2 -t 02:00:00 --reservation=g2020008_17`

`module load bioinfo-tools`

`module load MUMmer`

`nucmer /home/jennij/Genome_Analysis/analyses/02_genome_assembly/nucmer/sel2_NW_015504334.fna /home/jennij/Genome_Analysis/analyses/02_genome_assembly/soapdenovo/SOAPdenovo_output_K49.contig`

The output from NUCmer was then used as input for MUMmerplot. 

## MUMmerplot
MUMmerplot takes the input from e.g. NUCmer and from this creates a format suitable to plot. The result is a dotplot with one sequence laid out on the x-axis and one on the y-axis, then a dot is plotted at the positions where the two sequences have similarities. The purpose of doing this is to visualize how good the results from the assembly was. 

To perform this step the batch script [05_mummerplot.sh](https://github.com/JenniferJ95/Genome_Analysis/blob/master/codes/05_mummerplot.sh) was used. The result is seen in figure 1. As wanted, there was a straight line for the alignment, there were no breaks or similar in the line. But it was very low, the slope was not as steep as is preferred. Therefore, the next step was to remove too short contigs from the contig file from SOAPdenovo because that could be causing the result to be like this. 

![plot from mummerplot](https://github.com/JenniferJ95/Genome_Analysis/blob/master/images_wiki/mummerplot_1.png)
Figure 1: Plot from MUMmerplot for the contigs.

## Remove short contigs
It was necessary to remove short contigs to increase the quality of the assembly and the alignment. This is important to get the best possible results from the following steps in the analysis. Too many short contigs are not necessary to keep either since it can slow down the running time in the following steps during other analyses. 

To remove the short contigs a python script, [sequence_cleaner.py](https://github.com/JenniferJ95/Genome_Analysis/blob/master/codes/sequence_cleaner.py), was made. The script uses BioPython which is freely available tools for biological computations and was made with the inspiration of an already existing script that was found online. During this step all contigs shorter than 1000bp was removed, the length of contigs to remove can easily be modified in the script. 

For the new file with the removed short contigs, NUCmer and MUMmerplot were re-run in the same way as for the original file. The result of this run can be seen in figure 2. This plot looked much better, the slope was steeper and there were still no breaks or similar in the line created by all the dots in the plot. From this plot, the conclusion was made that the assembly had worked and was good enough to continue with the analysis with the contigs file for the removed short contigs. Because of this there was no need to run the genome assembly again using Spades, which could have been necessary if SOAPdenovo would not have given a good result. 

![mummerplot 2nd time](https://github.com/JenniferJ95/Genome_Analysis/blob/master/images_wiki/mummerplot_2out.png)
Figure 2: Plot from MUMmerplot after removing contigs shorter than 1000bp.