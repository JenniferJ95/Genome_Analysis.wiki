## SOAPdenovo
SOAPdenovo was used to do the genome assembly because this dataset contains short-reads. In the command I ran, I specified kmer (-K option) to 49, this because they had kmer as 49 in the article. The result from the assembly were then to be checked using mummerplot.

## Nucmer
To create a file that MUMmerplot can have as input, I chose to use nucmer on the result with contigs I got from soapdenovo. Nucmer use mummer and find all possible unique matches. Then this can be used in mummerplot.

## MUMmerplot
I used mummerplot to get a plot to show how good the assembly was that I got from the assembly made my soapdenovo. The plot I got was a straight line, but the slope was not as steep as it should have been. This can happen when there is a lot of short contigs, and therefore I had to remove them.

## Remove short contigs
To remove the short contigs I wrote a script using BioPython to remove all contigs that was shorter than 1000bp. The script was made with inspiration of one I found online. 

After removing all short contigs, nucmer and mummerplot was run in the same way as before again but on the new set of contigs. The result looked much better, the slope was steeper. From this plot, I made the conclusion that the assembly had worked good. Therefore, I did not run the genome assembly again with spades which I would have done if the assembly would have been bad. 