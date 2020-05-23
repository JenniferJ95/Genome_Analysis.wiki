## SOAPdenovo
SOAPdenovo is one of several tools that can be used to perform a de novo genome assembly. This one is suitable when you want to assembly short reads, like reads from Illumina as in this case. It can be used for large genome and has been proven good for genomes in human-size, which makes it suitable for this analysis since it handles a genome from a mammal. 

During the analysis, SOAPdenovo was run using the batch script [04_soapdenovo.sh](https://github.com/JenniferJ95/Genome_Analysis/blob/master/codes/04_soapdenovo.sh). In the command used, the flag -K was set to 49, which means that the kmer was specified to 49. This parameter was used because they used a kmer of 49 in the article. The result from the assembly was then checked using MUMmerplot. 

## Nucmer
To create a file that MUMmerplot can have as input, I chose to use nucmer on the result with contigs I got from soapdenovo. Nucmer use mummer and find all possible unique matches. Then this can be used in mummerplot.

## MUMmerplot
I used mummerplot to get a plot to show how good the assembly was that I got from the assembly made my soapdenovo. The plot I got was a straight line, but the slope was not as steep as it should have been. This can happen when there is a lot of short contigs, and therefore I had to remove them.

## Remove short contigs
To remove the short contigs I wrote a script using BioPython to remove all contigs that was shorter than 1000bp. The script was made with inspiration of one I found online. 

After removing all short contigs, nucmer and mummerplot was run in the same way as before again but on the new set of contigs. The result looked much better, the slope was steeper. From this plot, I made the conclusion that the assembly had worked good. Therefore, I did not run the genome assembly again with spades which I would have done if the assembly would have been bad. 